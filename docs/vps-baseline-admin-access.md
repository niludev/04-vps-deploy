# Week 5 notes

Project: `04-vps-deploy`.

## 1. My server

| Item | Value |
|---|---|
| Provider | Contabo |
| Plan | Cloud VPS 4: 4 CPU cores, 8 GB RAM, 100 GB disk |
| Region | EU |
| Operating system | Ubuntu 24.04.5 LTS |
| Default user | `root` |
| Cost | about 7 EUR per month |

The panel only shows "Linux" as the OS. I found the real version on the server with `cat /etc/os-release`.

My home VM uses Ubuntu 26.04.1, so the VPS is a different version. I check every output and do not assume it is the same.

The IP address is not written here on purpose.

## 2. Recovery options in the Contabo panel

I looked at the panel and did not click anything that changes the server.

| Option | What it does | Found? |
|---|---|---|
| VNC Control | A console in the browser. It works without SSH. | Yes, enabled |
| Create Snapshot | Saves the state of the server so I can go back. | Yes, no snapshot yet |
| Reset credentials | Sets the access data again (my guess: the root password; not checked). | Yes |
| Rescue System | Starts the server in a repair mode. | Yes |
| Reinstall | Wipes the server and installs the OS again. Last option. | Yes |
| Auto Backup | Automatic backups. | Paid add-on, not used |
| Manage Firewall | A firewall of the panel, outside the server. | Yes, not touched |

Note: the panel has its own firewall. It is a different layer from `ufw`, which runs inside the server. I will look at both in block 4.

## 3. State before hardening (2026-12-07)

| Check | Command | Result |
|---|---|---|
| Server uptime | `uptime -p` | up 9 minutes (at 12:55) |
| Open ports | `ss -tln` | SSH on port 22 for all addresses (IPv4 and IPv6). DNS on `127.0.0.53` and `127.0.0.54` (local only). |
| Firewall inside the server | `ufw status` | inactive |

Only port 22 is open to the internet. The firewall is off. Root can log in with a password.

## 4. Failed login attempts (real attacks)

Nobody knows this server, but bots already try to log in.

| What I counted | Command | Number |
|---|---|---|
| Failed logins since 1 Dec 00:00 | `lastb \| wc -l` | 58145 |
| "Failed password" messages today, 00:00 to about 14:17 | `timeout 60 journalctl -u ssh --since today --no-pager \| grep -c "Failed password"` | 2016 |

- 2016 in about 14 hours is about 140 attempts per hour.
- The `lastb` file begins on 1 Dec 00:00:05. I think Linux starts a new file each month (not checked). So 58145 is about 6.5 days, not the age of my server.
- In about 80 seconds (14:10 to 14:11) five different IP addresses tried to log in. So it is many bots, not one person.
- Names they tried: `root` and `contabo`. `contabo` does not exist on my server (log says "invalid user").
- The bots want a password login, mostly for `root`. Both are open now. Block 3 closes them. Block 4 (fail2ban) bans IPs that keep failing.

Problem I had: `journalctl -u ssh --no-pager | grep -c ...` without a time limit did not finish and I stopped it with Ctrl+C. I do not know the reason (maybe the journal is large). With `--since today` and `timeout 60` it worked.

## 5. Why not work as root every day (2026-12-08)

### What is root?
- The superuser (UID 0). No limits, no "are you sure?".
- It exists on every Linux server with the same name.

### Least privilege
- Every user or program gets only the access it needs.
- If it is hacked or makes a mistake, the damage stays small.

### Root login vs own user + sudo

| | Login as root | Own user + sudo |
|---|---|---|
| Audit trail | Only "root" is logged | My name + command + time are logged |
| Mistakes | Every command has full power | Full power only for one command |
| Password | The root password | My own password |
| Who can do it | Anyone with the root password | Only members of the `sudo` group |

Check the trail: `sudo journalctl _COMM=sudo -n 10 --no-pager`

### Why bots try root first
- `root` exists everywhere, so bots only need to guess the password.
- With root login off (block 3), they must guess the username AND have my key.

### If I skip this
- One typo as root can break the whole server.
- A hacked app running as root = the whole server is hacked.
- No record of who did what.

## 6. Three identities on the server

Two different things can have the same name. I always say which layer: Linux or PostgreSQL.

| Name | Layer | Job | SSH login | sudo | Created in |
|---|---|---|---|---|---|
| `<admin>` (me) | Linux | Admin work | Yes, key only | Yes | Block 2 |
| `appsvc` | Linux | Runs `app-sample` | No (`/usr/sbin/nologin`) | No | Block 5 |
| `appuser` | PostgreSQL | The app connects to the database | - | - | Week 4 / block 5 |

If the app is hacked, the attacker gets the rights of the Linux user that runs it. That is why the app runs as `appsvc`, not as root.

## 7. What I did in block 2

My real username and IP are not written here on purpose.

| Step | Where | Command | Result |
|---|---|---|---|
| New key | WSL | `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_contabo -C "nilu-wsl-to-contabo"` | 2 files, with passphrase |
| SSH config | WSL | `~/.ssh/config` with `Host contabo`, `IdentitiesOnly yes`, mode 600 | |
| Admin user | Server (root) | `adduser <admin>`, `usermod -aG sudo <admin>` | uid 1001, in `sudo` group |
| Public key | Server (root) | `authorized_keys`: `.ssh` 700, file 600, owner `<admin>` | Same key as my `.pub` |
| Key login | WSL, new window | `\ssh contabo` | Passphrase prompt, logged in as `<admin>` |
| sudo | Server | `sudo whoami` | `root` |
| Updates | Server | `sudo apt update`, `sudo apt upgrade` | 32 updates, new kernel waiting |
| Reboot | Server | `sudo reboot` | Key login works after reboot |

Why `IdentitiesOnly yes`: without it, ssh tries all my keys one after the other. Each wrong key counts as a failed try, and fail2ban (block 4) could ban me.

Why one key per computer + server: if one key leaks, I only remove that one.

## 8. Permission messages: client vs server

Same idea in both: "other people can access this file, so I do not trust it".

| Message | Who writes it | Where I see it | About which file |
|---|---|---|---|
| `UNPROTECTED PRIVATE KEY FILE` / `too open` | The client (my computer) | My own terminal | My private key |
| `Authentication refused: bad ownership or modes` | The server (sshd) | Server log: `journalctl -u ssh` | `~/.ssh` and `authorized_keys` on the server |

Why sshd refuses: if others can write to `authorized_keys`, they can add their own key and log in as me.

## 9. Expected vs saw

| Test | Expected | Saw |
|---|---|---|
| `sudo whoami` | Asks my password, prints `root` | `root`, after asking MY password (not root's) |
| `sudo` with 3 wrong passwords | `Sorry, try again.`, then `3 incorrect password attempts`; logged with my name | `Sorry, try again.` 3 times, the command did not run. The log shows `3 incorrect password attempts` with my name, TTY and command. |
| `uname -r` after reboot | The new kernel `6.8.0-155-generic` | `6.8.0-155-generic` (before: `6.8.0-151-generic`) |
| `ls /var/run/reboot-required` after reboot | `No such file or directory` | `No such file or directory`: no reboot needed anymore |

## 10. Problems I had in block 2

| Problem | Cause | Fix |
|---|---|---|
| `ssh contabo`: `Could not resolve hostname` | In my WSL `~/.bashrc`, `ssh` is an alias to Windows `ssh.exe`. It does not read the WSL `~/.ssh/config`. | Use `\ssh contabo` (the `\` skips the alias). I keep the alias for my VM. |
| `UNPROTECTED PRIVATE KEY FILE` | Same alias: Windows ssh does not understand Linux file permissions. The key was fine (`-rw-------`). | `\ssh`, no `chmod` needed |
| Server asked for a password | Wrong `User` in `~/.ssh/config`: that user does not exist on the server | Fixed the `User` line |
| `/home/<admin>` owned by root | Probably created `.ssh` with `mkdir -p` before `adduser` | `chown -R <admin>:<admin> /home/<admin>`. Right order: `adduser` first, then `.ssh` |
| Linux ssh asked to trust the server | WSL `known_hosts` did not know the server yet (I connected from another place before) | Compare with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server, then `yes` |