# Week 5: Firewall (ufw) and fail2ban

Date: 2026-12-10. Server: Ubuntu 24.04 VPS. Commands run on the **VPS** unless marked **WSL**.
Real IPs of my server and home, and my username, are replaced by `<VPS-IP>`, `<HOME-IP>`, `<admin>`.

## Contents

1. Three layers of protection
2. Reading the SSH log
3. Ports and `ss`
4. Firewall and ufw
5. fail2ban
6. Break test
7. Reducing log noise
8. Updates with apt
9. Verification checklist
10. Interview answers
11. Not checked yet

## 1. Three layers of protection

| Layer | Question it answers | If it is missing |
|---|---|---|
| **SSH key only** (main protection) | Can you prove who you are? | Bots can guess passwords and may get in |
| **ufw** | Which port do you want to reach? | A service left open by mistake is reachable from the internet |
| **fail2ban** | What have you done before? | Bots still cannot get in, but they retry without limit |

### Why do we need both ufw and fail2ban?

| What happens on the server | ufw | fail2ban (jail for sshd only) |
|---|---|---|
| Someone connects to PostgreSQL (5432) that was left open by mistake | **Blocks it** | Does nothing: it does not read the PostgreSQL log |
| One IP attacks SSH (22) again and again | Allows it: port 22 is open | **Bans it** |
| I log in with my key | Allows it | Does nothing: there is no error |

| | ufw | fail2ban |
|---|---|---|
| Job | Opens and closes ports | Bans an IP that makes errors |
| Decides based on | My rules | Log lines |
| When it acts | In advance, from the first packet | After several errors |
| Who it affects | Everyone, according to the rule | Only the IP that made the errors |
| How long | Until I change it | Until `bantime` ends |

**fail2ban decides, the firewall enforces.**

### Who can reach SSH, and who can get in?

| Who | Can connect to port 22? | Can log in? | Why |
|---|---|---|---|
| Bot with a password | Yes | No | The server does not accept password login at all |
| Bot with its own key | Yes | No | Its key is not in `authorized_keys` |
| Me with my private key | Yes | Yes | The matching public key is in `authorized_keys` |

- Reaching the door is not the same as getting in.
- Having *a* key is not enough: it must be the key the server knows.
- The key passphrase protects the private key file on **my** computer. It is not a server password and is not sent to the server.
- This protection assumes my private key stays safe and `sshd` is kept up to date.

## 2. Reading the SSH log

After password login was disabled, `Failed password` lines are no longer created. Bots still come.

```bash
# Lines with a failed password
sudo journalctl -u ssh --since today --no-pager | grep -c "Failed password"

# Lines from failed or unfinished connections
sudo journalctl -u ssh --since today --no-pager | grep -cE "Invalid user|\[preauth\]"

# Number of different IPv4 addresses in those lines
sudo journalctl -u ssh --since today --no-pager | grep -E "Invalid user|\[preauth\]" \
  | grep -oE "([0-9]{1,3}\.){3}[0-9]{1,3}" | sort -u | wc -l

# Last 15 lines, to read the real text
sudo journalctl -u ssh -n 15 --no-pager
```

| Part | Meaning |
|---|---|
| `-c` | Count matching **lines** |
| `-E` | Extended pattern; `\|` means "or" |
| `-o` | Print only the matching part (here: the IP) |
| `sort -u` | Sort and remove duplicates |
| `wc -l` | Count lines |

### My results

| When | What was counted | Number |
|---|---|---|
| 9 Dec, 00:00 until SSH hardening was loaded | `Failed password` | 1431 |
| 10 Dec | `Failed password` | 0 |
| 10 Dec, 00:00 to about 13:36 | `Invalid user` or `[preauth]` lines | 2702 |
| 10 Dec | Different IPv4 addresses | 176 |

- `0` means "this pattern was not found", **not** "nobody attacked". Always know what exactly is counted.
- Lines are not attempts: one connection can write several lines.
- 2702 / 176 is about 15 lines per IP on average. The average does not show how uneven it is.

### Log messages

| Text | Meaning |
|---|---|
| `Invalid user test1` | This user does not exist on the server |
| `maximum authentication attempts exceeded` | Too many tries in one connection, `sshd` cut it |
| `[preauth]` | The connection ended before login |
| `Accepted publickey` | Successful login with a key |
| `port 33368` | The port on the **client** side; it changes with every connection |

`sshd` only cuts that one **connection**. The bot comes back with a new one. fail2ban blocks the **IP**.

### Who logged in?

```bash
sudo journalctl -u ssh --no-pager | grep -oE "Accepted \S+ for \S+ from \S+" | sort | uniq -c
sudo journalctl -u ssh --no-pager | grep "Accepted"   # with times
who          # who is logged in now
last -n 10   # last 10 logins
```

`\S+` = one word without spaces. `uniq -c` = merge equal neighbouring lines and count them.
Any `Accepted` line from an unknown IP or user is serious: stop and investigate.

## 3. Ports and `ss`

A **port** is a number that says which program a packet is for. SSH uses 22.

```bash
ss -tln        # listening TCP programs
sudo ss -tulnp # also UDP, with program names
ss -tn         # established connections
```

`t` = TCP, `u` = UDP, `l` = listening, `n` = numbers instead of names, `p` = program (needs `sudo` to see other users' programs).

### Columns

| Column | Meaning |
|---|---|
| `State` | `LISTEN` = waiting; `ESTAB` = connected |
| `Recv-Q` | For `LISTEN`: connections waiting to be accepted |
| `Send-Q` | For `LISTEN`: maximum length of that queue |
| `Local Address:Port` | This end: where the program listens |
| `Peer Address:Port` | The other end: who is connected |
| `Process` | Empty without `-p` |

For listening programs, **Local Address** tells who can reach them:

- starts with `127.` = only inside the server
- `0.0.0.0` (IPv4) or `[::]` (IPv6) = reachable from outside, unless a firewall blocks it

In `LISTEN` lines nobody is connected yet, so Peer shows `*`.

Example of an established connection (made-up addresses):

```
State   Local Address:Port     Peer Address:Port
ESTAB   198.51.100.10:22       203.0.113.7:28164
```

Local = the server (port 22). Peer = whoever connected.

### My server

```
LISTEN  127.0.0.53%lo:53
LISTEN  0.0.0.0:22
LISTEN  127.0.0.54:53
LISTEN  [::]:22
```

- Port 22: `sshd`. The only TCP port reachable from outside.
- `127.0.0.53:53`: local DNS service of Ubuntu (`systemd-resolved`). Programs on the server ask it for the IP of a name.
- `127.0.0.54:53`: second entry of the same service; passes the question on almost unchanged.
- `%lo` = the loopback interface, only inside the server.

### "Not blocked" is not the same as "open"

A port is **open** when a program listens on it. With no firewall and no program, a connection gets `Connection refused`. The danger: the moment a program starts listening on `0.0.0.0`, it is reachable at once.

## 4. Firewall and ufw

Data travels in **packets** with a source IP, a destination port and a protocol. The firewall in the Linux kernel (**netfilter**) decides which packets pass. **ufw** (Uncomplicated Firewall) is a simple tool that writes its rules. The kernel does the filtering.

### How a new incoming connection is judged

1. Is there a rule for this port?
2. Yes: follow the rule.
3. No: follow the default (`deny`).

| Connection to | Rule? | Result |
|---|---|---|
| 22 | `allow 22/tcp` | Open |
| 5432, 80, 8000 | None | Blocked |

- **Stateful:** replies to connections that the server started are allowed back in.
- Rules are about ports and addresses, not people. ufw cannot tell me from a bot.
- Port 22 is open to everyone because my home IP can change. Allowing only my IP could lock me out.

### Setup

```bash
sudo ufw default deny incoming    # no rule = block incoming connections
sudo ufw default allow outgoing   # the server may connect out (apt update)
sudo ufw allow 22/tcp             # exception: anyone may reach SSH
sudo ufw show added               # list my rules
sudo ufw enable                   # switch on now and after reboot
sudo ufw status verbose           # check
```

While ufw is inactive, the first four commands block nothing.

**Lockout rules**

- Run `allow 22/tcp` **before** `enable`.
- Keep the old session open and test a login in a **new** window.
- If the new login fails: `sudo ufw disable` in the old session.
- The message `Command may disrupt existing ssh connections` is a general warning about open SSH sessions.

### My result

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

`disabled (routed)` = the server does not forward traffic for others. New login after `enable` worked.

## 5. fail2ban

A service that reads logs and bans an IP for some time after repeated errors. It is not a firewall: it adds a rule to the kernel firewall.

| Term | Meaning |
|---|---|
| **filter** | Pattern that finds a failure line and its IP |
| **action** | What happens on a ban (add a firewall rule) |
| **jail** | Named block of settings: filter + action + limits |
| `maxretry` | Number of failures allowed |
| `findtime` | Time window for counting them |
| `bantime` | How long the ban lasts |

- `sshd` is both a **program** (the SSH server) and the **name of the jail** that watches it.
- `fail2ban-server` runs in the background. `fail2ban-client` is the tool to ask it questions and give orders.
- Limits: it acts only after failures; an IP that tries once is not banned; it can ban me too.

### Install

```bash
sudo apt update
sudo apt install fail2ban
sudo systemctl status fail2ban   # installed is not the same as running
```

Expected: `enabled` (starts after reboot) and `active (running)`.

Start-up warning `'allowipv6' not defined ... Using default one: 'auto'` is harmless.

### Configuration files (`/etc/fail2ban/`)

Read in this order; a later file overrides an earlier one:

1. `jail.conf`: defaults for many jails. Do not edit, updates can overwrite it.
2. `jail.d/defaults-debian.conf`: Ubuntu settings.
3. `jail.local`: my settings.

(In `sshd` it is the opposite: the **first** value wins.)

`jail.d/defaults-debian.conf` on my server:

```ini
[DEFAULT]
banaction = nftables
banaction_allports = nftables[type=allports]
backend = systemd

[sshd]
enabled = true
```

- The ban is done with `nftables`, so a banned IP does **not** appear in `ufw status`.
- `backend = systemd` = read the journal.

My `/etc/fail2ban/jail.local` (in the repo: `deploy/jail.local`):

```ini
[sshd]
enabled = true
maxretry = 3
findtime = 10m
bantime = 1h
```

### Commands

```bash
sudo fail2ban-client -t                 # test the configuration
sudo systemctl restart fail2ban         # load it
sudo fail2ban-client status             # active jails
sudo fail2ban-client status sshd        # failures and banned IPs
sudo fail2ban-client get sshd maxretry  # 3
sudo fail2ban-client get sshd bantime   # 3600 (seconds)
sudo fail2ban-client get logtarget      # /var/log/fail2ban.log
sudo fail2ban-client set sshd banip 203.0.113.5     # ban by hand
sudo fail2ban-client set sshd unbanip 203.0.113.5   # unban
sudo grep -wE "Ban|Unban" /var/log/fail2ban.log | tail -n 10
```

`-w` = whole words only (without it, `Ban` also matches `Fail2Ban`).

| In `status sshd` | Meaning |
|---|---|
| `Currently failed` | Failures being counted now |
| `Total failed` | All failures seen since the start |
| `Currently banned` / `Banned IP list` | IPs blocked now |
| `Total banned` | All bans since the start |

## 6. Break test: I banned myself

Safety: set `bantime = 2m` first, so the ban ends by itself. An open session may also freeze during the ban, so it is not a safe way back.

**WSL**, several times:

```bash
\ssh -l testfake contabo
```

| Message | Who said no | Meaning | Where to look |
|---|---|---|---|
| `Permission denied (publickey)` | `sshd` | I reached SSH, identity not accepted | Key or user |
| `Connection refused` (after 3 failures) | Firewall rule from fail2ban | I did not reach `sshd` | Network, firewall, ban, service |

```
15:54:23 [sshd] Ban <HOME-IP>
15:56:23 [sshd] Unban <HOME-IP>
```

- The ban ended after exactly 2 minutes. Then I set `bantime = 1h`.
- A limit on tries **inside one connection** is different: I can reconnect at once. A fail2ban ban blocks new connections, even with the right key.
- Manual ban and unban of `203.0.113.5` worked.
- A real bot (`<BOT-IP>`) was banned, released after 2 minutes and banned again.

## 7. Reducing log noise

Noise = thousands of lines from failed attempts. It hides important events. Zero is not realistic while port 22 is public.

| Method | Effect | Cost or risk |
|---|---|---|
| fail2ban | Fewer repeated tries per IP | New IPs keep coming |
| Change port 22 | Fewer simple bots | No real extra security |
| ufw: SSH only from my IP | Almost none in the SSH log | Locked out if my IP changes |
| SSH only through a VPN | Almost none in the SSH log | More setup, needs a recovery way |

## 8. Updates with apt

| Command | Job |
|---|---|
| `apt update` | Refresh the package list. Installs nothing |
| `apt list --upgradable` | Show packages with a newer version |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install X` | Install package X |

- `Hit` = list unchanged, `Get` = new list downloaded, `noble` = Ubuntu 24.04.
- `Could not open lock file ... are you root?` = `sudo` is missing.
- Packages waiting that day: `cloud-init`, `rsyslog` (security), `tmux`.

## 9. Verification checklist

| Command | Expected |
|---|---|
| `sudo ufw status verbose` | active, deny incoming, only 22/tcp (v4 and v6) |
| `\ssh contabo` (WSL, new window) | Login works |
| `sudo systemctl is-enabled fail2ban` | `enabled` |
| `sudo systemctl is-active fail2ban` | `active` |
| `sudo fail2ban-client status` | Jail list: `sshd` |
| `sudo fail2ban-client get sshd maxretry` | `3` |
| `sudo fail2ban-client get sshd bantime` | `3600` |

## 10. Interview answers

**Firewall vs fail2ban?** A firewall allows or blocks by fixed rules (port, address). fail2ban watches logs and bans IPs that behave badly. fail2ban decides, the firewall enforces.

**If fail2ban stops, can bots get in?** No. Password login is disabled, so without my private key they cannot log in. fail2ban only reduces repeated attempts and log noise.

**fail2ban but no firewall: what risk remains?** A service left listening by mistake is reachable from the internet.

## 11. Not checked yet

- Default values without `jail.local` (from memory: `maxretry 5`, `findtime 10m`, `bantime 10m`). Check:
  `grep -E '^(maxretry|findtime|bantime)[[:space:]]*=' /etc/fail2ban/jail.conf`
- Program names in `sudo ss -tulnp` (and which UDP ports are open).
- My own connection in `ss -tn`.
- What happens to an already open SSH session during a ban.
- The firewall in the Contabo panel (a separate layer outside the server).