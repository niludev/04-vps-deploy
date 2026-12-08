# Summary

Project: `02-vps-deploy`.

This file collects, block by block, what I did, the commands, the concepts and the rules.

| Block | Topic |
|---|---|
| 1 | Cloud concepts and first contact with my VPS |
| 2 | Non-root admin user and key login |

---

# Block 1: Cloud concepts and first contact with my VPS

## 1. The big idea

My app needs a computer that is always on, so other people can reach it. I can:

1. Buy a computer and run it myself (power, internet, repairs).
2. Rent a computer from a company. This is called **cloud**: someone else's computer that I use over the internet.
3. Rent only the finished result and never touch a computer.

The three service models (IaaS, PaaS, SaaS) are three levels of renting. The difference is how much work the provider does and how much stays with me.

---

## 2. IaaS, PaaS, SaaS

House example:

| Model | Like | What I get | What stays with me |
|---|---|---|---|
| **IaaS** | Empty land with water and power | An empty computer (virtual machine) | Install the OS, programs, security, updates, my app |
| **PaaS** | A furnished flat | A computer with OS and Python ready | Only upload my code |
| **SaaS** | A hotel | The finished program | Only use it (like Gmail) |

From IaaS to SaaS: less work for me, but also less control.

Examples: IaaS = Contabo VPS, AWS EC2. PaaS = Heroku, Render. SaaS = Gmail, GitHub.

**My Contabo VPS is IaaS.** The provider gives me an empty Ubuntu machine. Installing, securing and running my app is my job. That is the whole of week 5.

---

## 3. Shared responsibility

Who does the work in each layer:

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Hardware, power, datacenter | Provider | Provider | Provider |
| Virtualization (hypervisor) | Provider | Provider | Provider |
| Operating system and its patches | **Me** | Provider | Provider |
| Python and libraries | **Me** | Provider | Provider |
| App code and its patches | **Me** | **Me** | Provider |
| My data, users, access | **Me** | **Me** | **Me** |

On my Contabo VPS:

- OS patches: me (`apt upgrade`, block 2).
- App patches: me.
- Hardware and hypervisor: Contabo.

Even with SaaS, my data and my accounts are still my job.

---

## 4. What is a VPS?

**VPS = Virtual Private Server.**

| Word | Meaning |
|---|---|
| Server | A computer that is always on and serves others |
| Virtual | Not a real computer, a virtual machine |
| Private | A part of the machine is only mine (own CPU, RAM, disk) |

Contabo has a very strong computer in a datacenter. It splits it into many virtual machines and rents each one. Customers cannot see each other's machines.

I already know this idea: my VirtualBox VM `ubuntu-server-lab` is a virtual machine inside my own PC. A VPS is the same thing, but on a company's computer and on the internet.

| | My home VM | VPS |
|---|---|---|
| Real computer under it | My PC | Contabo's computer |
| Network | NAT, only I can reach it (`127.0.0.1:2222`) | Public IP, the whole internet can reach it |
| Always on? | Only while my PC runs | Yes |
| Recovery | My VirtualBox snapshots | Contabo panel (see section 5) |
| Cost | Free | about 7 EUR per month |
| Commands | `ssh`, `apt`, `systemctl` | The same |

The biggest difference is the **public IP**. Anyone can try to connect. That is why securing the server matters.

---

## 5. Contabo panel: what I found

The panel is the Contabo website where I manage my server. It has two versions (`my.contabo.com` and `new.contabo.com`) with separate logins.

| Item | What I saw |
|---|---|
| Status | Running |
| Plan | Cloud VPS 4 (2026): 4 cores, 8 GB RAM, 100 GB disk |
| Contract | 1 month, region EU |
| OS in the panel | Only "Linux" (the real version I found on the server) |
| Default user | `root` |

Recovery options (I only looked, I did not click anything that changes the server):

| Option | What it does | Found |
|---|---|---|
| **VNC Control** | A console in the browser. Works without SSH. If I lock myself out of SSH, I can still get in here. | Yes, enabled |
| **Create Snapshot** | Saves the server state. I can go back later. | Yes, 0 snapshots so far |
| **Reset credentials** | Sets access data again (my guess: root password, not checked) | Yes |
| **Rescue System** | Starts a repair mode | Yes |
| **Reinstall** | Wipes everything and installs the OS again. Last option. | Yes |
| Auto Backup | Automatic backups | Paid add-on, not used |
| **Manage Firewall** | The panel's own firewall, outside the server | Yes, not touched |

Important: the panel firewall is a **different layer** from `ufw`. The panel firewall is outside the server, `ufw` runs inside it. Block 4 looks at both.

Install vs Reinstall: if I had seen "Install Instance", the server would not be installed yet. I saw "Reinstall", so it is installed.

---

## 6. Commands I used

### On the server (I was logged in as root)

| Command | What it does | What I saw |
|---|---|---|
| `ssh root@<SERVER_IP>` | Connect to the server (run on my own PC) | Worked with the password |
| `cat /etc/os-release` | Show the OS ID card | Ubuntu 24.04.5 LTS (noble) |
| `uptime -p` | How long the server has run | up 9 minutes |
| `ss -tln` | Which ports wait for connections | Only port 22 open to the internet |
| `ufw status` | Firewall inside the server | inactive (off) |
| `timeout 20 journalctl -n 5 --no-pager` | Last 5 lines of the system log | Real login attempts |
| `timeout 20 journalctl -u ssh -n 15 --no-pager` | Last 15 lines of the SSH log | Failed logins from bots |
| `lastb \| head -n 5` | First 5 failed logins (from a separate file) | Bots trying `root` and `contabo` |
| `lastb \| wc -l` | Count of failed logins | 58145 |
| `lastb \| tail -n 3` | Last lines, shows when the file begins | `btmp begins Tue Dec 1 00:00:05` |
| `timeout 60 journalctl -u ssh --since today --no-pager \| grep -c "Failed password"` | Count of wrong passwords today | 2016 |

### New things explained

| Thing | Meaning |
|---|---|
| `timeout 20 command` | Run the command, but stop it after 20 seconds |
| `journalctl -u ssh` | Show the log of the SSH service |
| `-n 15` | Only the last 15 lines |
| `--no-pager` | Print everything at once, no scrolling screen |
| `--since today` | Only entries from 00:00 today |
| `grep -c "text"` | Count the lines that contain the text |
| `\|` (pipe) | Send the output of one command into the next |
| `head -n 5` / `tail -n 3` | First 5 / last 3 lines |
| `wc -l` | Count lines |
| `lastb` | List of failed logins |

---

## 7. How to read `ss -tln`

A **port** is like a door number in a building. The IP is the address of the building. Each service listens behind one door. SSH uses door 22.

Flags: `-t` TCP only, `-l` only listening, `-n` show numbers, not names.

My output:

| Row | Meaning | Reachable from the internet? |
|---|---|---|
| `0.0.0.0:22` | SSH on all IPv4 addresses | **Yes** |
| `[::]:22` | SSH on all IPv6 addresses | **Yes** |
| `127.0.0.53%lo:53` | DNS resolver (turns names into IPs) | No, only this machine |
| `127.0.0.54:53` | Also DNS (from memory: `systemd-resolved`) | No, only this machine |

Rule from week 4: `127.x.x.x` means only inside this machine. `0.0.0.0` means all addresses.

Columns: `Local Address:Port` is the important one. `Peer Address` `0.0.0.0:*` means any client. `Recv-Q` and `Send-Q` are queues, not important now. `Process` is empty because I did not use `-p`.

Result: only **one door** is open to the internet: port 22.

---

## 8. `/etc/os-release`

This file is the OS ID card.

| Line | Meaning |
|---|---|
| `PRETTY_NAME="Ubuntu 24.04.5 LTS"` | Full name |
| `VERSION_ID="24.04"` | Version (2024, April) |
| `VERSION_CODENAME=noble` | Code name (Noble Numbat) |
| `ID=ubuntu`, `ID_LIKE=debian` | Ubuntu is in the Debian family, so it uses `apt` |
| `HOME_URL`, `SUPPORT_URL`, ... | Web links, not important |

**LTS = Long Term Support.** Ubuntu gives security fixes for many years. On servers I always use LTS.

My VM is Ubuntu 26.04.1 and the VPS is 24.04.5. Commands are almost the same, but I check every output.

---

## 8b. SSH host fingerprint

The first time I connect, SSH says it cannot confirm the host and shows a **fingerprint**. It means: "I have not seen this server before. Is it the right one?"

The fingerprint is like the ID of the server. If someone stands in the middle and pretends to be my server, the fingerprint is different. If I answer `yes`, SSH saves it. If it changes later, SSH warns me.

(My own answer to "what attack does this stop?" is still a TODO in my notes.)

---

## 9. How to read a log line

`Dec 07 14:11:08 vmd209936 sshd[1733]: Failed password for root from 103.77.173.222 port 45286 ssh2`

| Part | Meaning |
|---|---|
| `Dec 07 14:11:08` | Date and time |
| `vmd209936` | Name of my server |
| `sshd[1733]` | The SSH program, process number 1733 (new for each connection) |
| `Failed password for root` | Wrong password for user `root` |
| `from 103.77.173.222` | IP of the one who tried |
| `port 45286`, `ssh2` | Not important |

Message types:

| Message | Meaning |
|---|---|
| `Failed password for root` | User exists, password wrong |
| `Failed password for invalid user contabo` | User does not exist. Bots guess common names, even the provider's name. |
| `check pass; user unknown` | Same: unknown user |
| `pam_unix(sshd:auth): authentication failure ... rhost=IP` | PAM (the Linux login checker) refused. `rhost` is the attacker's IP. |
| `Connection closed by authenticating user root ... [preauth]` | Connection closed during login. `[preauth]` means before login, nobody got in. |
| `Connection closed by IP port` | Connected and left without trying (scanner) |
| `Received disconnect` | The attacker's program hung up |

`lastb` line: `root  ssh:notty  103.77.173.222  Mon Dec 7 14:11 - 14:11 (00:00)`
`ssh:notty` means through SSH and without a terminal, so no session was opened.

---

## 10. What I found (real numbers)

| What | Number |
|---|---|
| Server uptime when I looked | 9 minutes |
| Failed logins since 1 Dec 00:00 (`lastb`) | 58145 |
| "Failed password" today, 00:00 to about 14:17 | 2016 (about 140 per hour) |
| Different IPs in about 80 seconds | 5 |
| Names tried | `root`, `contabo` |

Notes:

- The `lastb` file begins on 1 Dec. I think Linux starts a new file each month (not checked). So 58145 is about 6.5 days, not the age of my server.
- It is many bots, not one person.
- Nobody knows my server, but bots find new IPs fast.
- The bots want a **password login**, mostly for **root**. Both are open now.

What fixes it:

| Problem now | Fixed in |
|---|---|
| Root can log in | Block 3 (SSH hardening) |
| Password login is allowed | Block 3 |
| Unlimited tries | Block 4 (fail2ban) |
| Firewall off | Block 4 (ufw) |

---

## 11. Rules to remember

Lockout rules (for SSH, ufw, fail2ban):

1. Make a recovery point first (snapshot, or know the VNC console).
2. Keep the old session open.
3. Test in a NEW window.
4. Only then close the old session.

Other rules:

- Never write a password or the real IP in the repo or in chat.
- Do not click Reinstall, Install or Reset credentials without a decision.
- Predict first: write one line "I expect X" before I run a command.
- Nothing straight to `main`: branch, pull request, merge.
- Run `gitleaks` by hand before every push.
- Notes in my own words, English repo, Conventional Commits.

---

## 12. Problems and lessons

| Problem | What happened | Lesson |
|---|---|---|
| `journalctl -u ssh --no-pager \| grep -c ...` did not finish | I stopped it with Ctrl+C. The reason is unknown (maybe a big journal, a guess). | Use `--since today` and `timeout 60`, or `-n 15` |
| My uptime guess was wrong | I expected hours, it was 9 minutes | A prediction can be wrong. That is why we write it first. |
| Explanations without an intro | Tables first confused me | Always: plain explanation first, then table or command |

---

# Block 2: Non-root admin user and key login

## 13. What is root?

- The superuser (UID 0). No limits, no "are you sure?".
- Exists on every Linux server with the same name.
- On my VPS, Contabo gave me only `root` (section 5).

---

## 14. Least privilege

- Every user or program gets only the access it needs.
- If it is hacked or makes a mistake, the damage stays small.

---

## 15. Why not work as root every day?

| | Login as root | Own user + sudo |
|---|---|---|
| Audit trail | Only "root" is logged | My name + command + time are logged |
| Mistakes | Every command has full power | Full power only for one command |
| Who can do it | Anyone with the root password | Only members of the `sudo` group |

Check the trail: `journalctl _COMM=sudo`

---

## 16. Why bots try root first

- `root` exists everywhere, so bots only need to guess the password (I saw this in section 10).
- With root login off (block 3), they must guess the username AND have my key.

---

## 17. Three identities on my server

Same idea, different layers. Do not mix them up.

| Identity | Layer | Job | SSH login | sudo | Created in |
|---|---|---|---|---|---|
| My admin user | Linux | A human who manages the server | Yes (key only) | Yes | Block 2 |
| `appsvc` | Linux | Runs the `app-sample` process | No | No | Block 5 |
| `appuser` | PostgreSQL (role) | The app uses it to connect to the database | No | No | Week 4 |

Service user details:

| | My admin user | `appsvc` |
|---|---|---|
| Who | A human | A program |
| Shell | `/bin/bash` | `/usr/sbin/nologin` |
| Home | `/home/<my-name>` | None, only `/opt/app-sample` |

Why the name `appsvc`: `svc` = service. `appuser` stays the database role, so the two are not confused.

---

## 18. If I skip this

- One typo as root can break the whole server.
- A hacked app running as root = the whole server is hacked.
- No record of who did what.

---

## 19. My prediction

If someone hacks `app-sample` through a bug, they get the rights of the Linux user that runs the process.

- If it runs as `appsvc`, can the attacker read `/etc/shadow`?
  I expect: No. `/etc/shadow` (password hashes) is readable only by root and the `shadow` group.
  But the attacker CAN read what `appsvc` can read: the app files and `/etc/app-sample/app.env`
  (the database password). So least privilege makes the damage small, not zero.
- If it runs as root?
  I expect: Yes. Root can read `/etc/shadow`, change any file, add users and own the whole server.
 
Check later (block 5): `ls -l /etc/shadow` and `sudo -u appsvc cat /etc/shadow`
(I expect "Permission denied").

---

## 20. Commands I used

### first look at the server

| Command | What it does |
|---|---|
| `ssh root@<IP>` | Log in to the server as root (password, first time only) |
| `cat /etc/os-release` | Show the OS name and version |
| `uptime -p` | How long the server has been running |
| `ss -tln` | Show open TCP ports that wait for connections (`-t` TCP, `-l` listening, `-n` numbers) |
| `ufw status` | Is the firewall inside the server on or off |
| `timeout 20 journalctl -u ssh -n 15 --no-pager` | Last 15 lines of the SSH log; stop after 20 seconds |
| `timeout 60 journalctl -u ssh --since today --no-pager \| grep -c "Failed password"` | Count today's failed password logins |
| `lastb \| wc -l` | Count failed logins in the current `btmp` file |

### admin user and key login

| Command | Where | What it does |
|---|---|---|
| `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_contabo -C "nilu-wsl-to-contabo"` | WSL | Make a new key pair with a clear name and a comment |
| `nano ~/.ssh/config` | WSL | `Host contabo` block: IP, user, key, `IdentitiesOnly yes` |
| `chmod 600 ~/.ssh/config` | WSL | Only I can read and write the config |
| `cat ~/.ssh/id_ed25519_contabo.pub` | WSL | Show the public key to copy it |
| `type ssh` | WSL | Show which `ssh` runs (here: alias to `ssh.exe`) |
| `\ssh contabo` | WSL | Run Linux ssh, skip the alias |
| `adduser <admin>` | Server (root) | Create a user with home folder and password |
| `usermod -aG sudo <admin>` | Server (root) | Add the user to the `sudo` group (`-a` = add, do not replace) |
| `id <admin>` | Server | Show user id and groups |
| `mkdir -p /home/<admin>/.ssh` | Server (root) | Create the `.ssh` folder |
| `nano /home/<admin>/.ssh/authorized_keys` | Server (root) | Paste my public key |
| `chmod 700 /home/<admin>/.ssh` | Server (root) | Folder: only the owner can read, write, enter |
| `chmod 600 /home/<admin>/.ssh/authorized_keys` | Server (root) | File: only the owner can read and write |
| `chown -R <admin>:<admin> /home/<admin>` | Server (root) | Give the home folder and everything in it to the user |
| `ls -la` / `ls -ld` | Server | Show permissions and owner (`-d` = the folder itself) |
| `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Server | Show the server's fingerprint, to compare before `yes` |
| `whoami` | Server | Which user runs this command |
| `sudo whoami` | Server | Run one command as root (prints `root`) |
| `sudo -k` | Server | Forget the saved sudo password |
| `sudo journalctl _COMM=sudo -n 10 --no-pager` | Server | Last 10 sudo log lines: who, where, what |
| `sudo apt update` | Server | Get the list of new package versions (installs nothing) |
| `apt list --upgradable` | Server | Show packages that can be updated |
| `sudo apt upgrade` | Server | Install the updates |
| `ls /var/run/reboot-required` | Server | If the file exists, the server needs a reboot |
| `uname -r` | Server | Kernel version that runs now |
| `sudo reboot` | Server | Restart the server |