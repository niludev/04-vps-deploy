# Setup checklist

Server: Contabo Cloud VPS 4, Ubuntu 24.04 LTS.
Rule: every step has a command and the output I expect. Checked on my real server on 2026-12-07.

Replace `<SERVER_IP>` with the IP from the Contabo panel. Never write the real IP or any password in this repo.

## 0. Server facts

Contabo panel: open the server page and check these values.

| Item | Expected |
|---|---|
| Status | Running |
| Plan | Cloud VPS 4 (4 cores, 8 GB RAM, 100 GB disk) |
| Default user | `root` |
| Recovery options | VNC Control, Create Snapshot, Reset credentials, Rescue System, Reinstall |

The panel shows only "Linux" for the OS. Check the real version on the server (step 1).

## 1. First login (root, password)

Run on my own computer:

```bash
ssh root@<SERVER_IP>
```

Expected: the first time, SSH asks if I trust the host and shows a fingerprint. This is the host-key question. I answer `yes` only for my own server. SSH then saves the key. If the key changes later, SSH warns me.

Then on the server:

```bash
cat /etc/os-release
```

Expected: `PRETTY_NAME="Ubuntu 24.04.5 LTS"` (the last number can be higher later).

## 2. State before hardening

Run on the server as root:

```bash
uptime -p
ss -tln
ufw status
```

Expected:

| Command | Expected output |
|---|---|
| `uptime -p` | `up ...` (how long the server has run) |
| `ss -tln` | Port 22 on `0.0.0.0` and `[::]`. DNS on `127.0.0.53` and `127.0.0.54` (local only). |
| `ufw status` | `Status: inactive` |

This is the "before" state. After blocks 3 and 4 it must look different.

## 3. Count failed logins (before hardening)

```bash
lastb | wc -l
timeout 60 journalctl -u ssh --since today --no-pager | grep -c "Failed password"
```

Expected: two numbers. On 2026-12-07 I saw 58145 (since 1 Dec) and 2016 (today until 14:17). The numbers will differ.

Do not run `journalctl -u ssh --no-pager | grep -c ...` without `--since`. It did not finish on my server. `timeout 60` stops the command after 60 seconds.

To read the last log lines:

```bash
timeout 20 journalctl -u ssh -n 15 --no-pager
```

## Admin user and key login
| # | Where | Command | Expected |
|---|---|---|---|
| 1 | Local (WSL) | `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_<servername> -C "<name>"` | 2 files, private key `-rw-------` |
| 2 | Local (WSL) | `~/.ssh/config` with `Host contabo`, `chmod 600` | |
| 3 | Server (root) | `adduser <admin>` (BEFORE creating .ssh) | home owned by `<admin>` |
| 4 | Server (root) | `usermod -aG sudo <admin>` + `id <admin>` | `sudo` in groups |
| 5 | Server (root) | `.ssh` 700, `authorized_keys` 600, `chown -R <admin>:<admin>` | `drwx------` / `-rw-------` |
| 6 | Local (new window) | `\ssh contabo` | passphrase prompt, no password prompt |
| 7 | Server | `sudo whoami` | `root` |
| 8 | Server | `sudo apt update && sudo apt upgrade` | no upgradable packages left |
| 9 | Server | `ls /var/run/reboot-required` -> `sudo reboot` if present | `uname -r` shows new kernel |

Note: in my WSL, `ssh` is an alias to Windows `ssh.exe`. Use `\ssh` for the VPS.