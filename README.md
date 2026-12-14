# 04-vps-deploy

## Problem
Run `app-sample` (a small API with PostgreSQL) on one VPS in a safe and repeatable way. It must survive a crash and a reboot.

## Architecture

```
Laptop --- SSH tunnel (port 22) ---> VPS (Ubuntu)
                                     |-- ufw: only 22/tcp open
                                     |-- fail2ban: bans repeated failed SSH logins
                                     |-- systemd -> app-sample (user appsvc, 127.0.0.1:8000)
                                                      |
                                                      v
                                           PostgreSQL (127.0.0.1:5432)
```

## Tech

| Part | Version |
|---|---|
| Ubuntu | 24.04 |
| Python | 3.12.3 |
| PostgreSQL | 16 |
| app-sample (wheel) | 0.2.0 |
| FastAPI | 0.165.0 |
| systemd, ufw, fail2ban | Ubuntu packages |

## How to run
Short version, for a hardened server with PostgreSQL, the database, and the user `appsvc` already created.

1. Build the wheel in the `app-sample` repo: `python -m build`
2. Copy the wheel and a bundle (`alembic.ini`, `migrations/`, `requirements.lock`) to `/opt/app-sample/release`.
3. Create the venv `/opt/app-sample/venv` and install: `pip install -c requirements.lock <wheel>`
4. Create `/etc/app-sample/app.env` (owner `root:appsvc`, mode `640`):
   `DATABASE_URL=postgresql+psycopg://appuser:CHANGE_ME@localhost:5432/appdb`
5. Run `alembic upgrade head` as `appsvc` with the env file loaded.
6. Copy `deploy/app-sample.service` to `/etc/systemd/system/`.
7. `sudo systemctl daemon-reload`, then `sudo systemctl start app-sample` and `sudo systemctl enable app-sample`.
8. From the laptop: `ssh -L 8000:127.0.0.1:8000 <server>`, then open `http://127.0.0.1:8000/health`.

## What I learned
- `start` runs a service now, `enable` runs it at boot.
- `active` does not prove that the app works. `/health` does.
- The journal shows why a service failed.
- An SSH tunnel reaches a private port without opening it.

### One thing that broke
Files extracted with `sudo tar` had the wrong owner and were group-writable. I fixed this with `chown -R root:appsvc` and `chmod -R g-w`.

## Security notes
- SSH: key login only, root login off.
- ufw: incoming denied by default, only 22/tcp allowed.
- fail2ban protects SSH.
- The app runs without root rights and listens only on localhost.
- No real password is in this repo.
- Left on purpose: no HTTPS, no authentication on the endpoints, app not public.

## Cost
VPS: about 7 EUR per month.