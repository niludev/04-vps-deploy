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


## SSH hardening
| # | Where | Command | Expected |
|---|---|---|---|
| 1 | Contabo panel | Create a snapshot | A recovery point exists |
| 2 | Server | `sudo nano /etc/ssh/sshd_config.d/00-hardening.conf` with `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes` | |
| 3 | Server | `sudo sshd -t` | no output |
| 4 | Server | `sudo systemctl reload ssh` (keep the old session open) | no output |
| 5 | Local (new window) | `\ssh contabo` | login works |
| 6 | Local (WSL) | `\ssh -o PubkeyAuthentication=no contabo` | `Permission denied (publickey)` |
| 7 | Local (WSL) | `\ssh -l root contabo` | `Permission denied (publickey)` |

## Firewall and fail2ban
| # | Where | Command | Expected |
|---|---|---|---|
| 1 | Server | `sudo ufw default deny incoming`, `sudo ufw default allow outgoing` | defaults changed |
| 2 | Server | `sudo ufw allow 22/tcp` (BEFORE enable) | rule added |
| 3 | Server | `sudo ufw enable` | firewall active |
| 4 | Local (new window) | `\ssh contabo` | login works |
| 5 | Server | `sudo apt install fail2ban` | installed |
| 6 | Server | `sudo nano /etc/fail2ban/jail.local`: `[sshd]`, `enabled = true`, `maxretry = 3`, `findtime = 10m`, `bantime = 1h` | |
| 7 | Server | `sudo fail2ban-client -t`, then `sudo systemctl restart fail2ban` | test OK |
| 8 | Server | `sudo fail2ban-client get sshd bantime` | `3600` |

## Database, service user, release
| # | Where | Command | Expected |
|---|---|---|---|
| 1 | Server | `sudo apt install postgresql python3-venv` | installed |
| 2 | Server | `PGPASS=$(openssl rand -hex 24)` | no output |
| 3 | Server | `echo "CREATE ROLE appuser LOGIN PASSWORD '$PGPASS';" \| sudo -u postgres psql` | `CREATE ROLE` |
| 4 | Server | `sudo -u postgres createdb -O appuser appdb` | no output |
| 5 | Server | `sudo adduser --system --group --no-create-home --shell /usr/sbin/nologin appsvc` | `id appsvc` shows only its own group |
| 6 | Server | `sudo mkdir -p /opt/app-sample/release /etc/app-sample` | |
| 7 | Server | `echo "DATABASE_URL=postgresql+psycopg://appuser:${PGPASS}@localhost:5432/appdb" \| sudo tee /etc/app-sample/app.env > /dev/null` | password not shown |
| 8 | Server | `sudo chown root:appsvc /etc/app-sample/app.env`, `sudo chmod 640 /etc/app-sample/app.env` | `-rw-r----- root appsvc` |
| 9 | Build machine -> server | Copy the wheel and `app-bundle.tar.gz` with `scp` to `/tmp`, then move them to `release` | files present |
| 10 | Server, in `release` | `sudo tar -xzf app-bundle.tar.gz` | files extracted |
| 11 | Server | `sudo chown -R root:appsvc /opt/app-sample`, `sudo chmod -R g-w,o-rwx /opt/app-sample` | no group write |
| 12 | Server | `sudo python3 -m venv /opt/app-sample/venv` | venv created |
| 13 | Server, in `release` | `sudo /opt/app-sample/venv/bin/pip install -c requirements.lock app_sample-0.2.0-py3-none-any.whl` | installed |
| 14 | Server | `sudo -u appsvc bash -c 'set -a; source /etc/app-sample/app.env; set +a; cd /opt/app-sample/release && /opt/app-sample/venv/bin/alembic upgrade head'` | `Running upgrade` lines |

## systemd service
| # | Where | Command | Expected |
|---|---|---|---|
| 1 | Server | Copy `deploy/app-sample.service` to `/etc/systemd/system/` | file present |
| 2 | Server | `sudo systemctl daemon-reload` | no output |
| 3 | Server | `sudo systemctl start app-sample` | `is-active` shows `active` |
| 4 | Server | `sudo systemctl enable app-sample` | symlink created |
| 5 | Server | `curl -i http://127.0.0.1:8000/health` | `200 OK` |
| 6 | Local (WSL) | `\ssh -L 8000:127.0.0.1:8000 contabo`, open `/health` in the browser | `{"status":"ok"}` |

## Final verification
| # | Command | Expected | OK |
|---|---|---|---|
| 1 | `sudo sshd -T \| grep -Ei "permitrootlogin\|passwordauthentication\|pubkeyauthentication"` | `no`, `no`, `yes` | [ x ] |
| 2 | `sudo ufw status verbose` | active, deny incoming, only `22/tcp` | [ x ] |
| 3 | `sudo fail2ban-client status sshd` | jail status shown | [ x ] |
| 4 | `systemctl is-enabled app-sample fail2ban postgresql` | `enabled` three times | [ x ] |
| 5 | `sudo ss -tlnp` | outside only `:22`; `8000` and `5432` on localhost | [ x ] |
| 6 | `sudo ls -l /etc/app-sample/app.env` | `-rw-r----- root appsvc` | [ x ] |
| 7 | `curl -i http://127.0.0.1:8000/health` | `200 OK` | [ x ] |