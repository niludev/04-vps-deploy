# Week 5: Running the app with systemd

Server name, user names, SSH alias and process IDs in these notes are **fake examples**.

| Real thing | Name used here |
|---|---|
| Server hostname | `server01` |
| SSH host alias | `myserver` |
| Linux user that runs the app | `svcapp` |

## 1. The problem
When I start the app by hand, it depends on my terminal. If I press `Ctrl+C`, close the terminal, the app crashes or the server reboots, nothing starts it again.

## 2. Concepts

| Term | Meaning |
|---|---|
| **systemd** | The first program that starts at boot. It manages services. |
| **Service** | A program that runs in the background. |
| **Unit** | Anything systemd manages. The ending of the name shows the type. |
| `.service` | A unit that runs a real program. |
| `.target` | Not a program. A name for a boot stage or a group of units. |
| `network.target` | The stage where the network has been started. |
| `multi-user.target` | The normal working stage of a server (no desktop needed). |
| **Unit file** | A text file that tells systemd how to run a unit. |
| **Journal** | The central log of systemd. |
| **Symlink** | A file that only points to another file. |

| Where unit files live | Who writes them |
|---|---|
| `/usr/lib/systemd/system/` | Ubuntu and installed packages |
| `/etc/systemd/system/` | The admin (me) |

`postgresql.service` is a management unit. The real database runs as `postgresql@16-main.service`.

## 3. My unit file
File: `/etc/systemd/system/app-sample.service`

```ini
[Unit]
Description=app-sample API
After=network.target postgresql.service

[Service]
User=svcapp
WorkingDirectory=/opt/app-sample
EnvironmentFile=/etc/app-sample/app.env
ExecStart=/opt/app-sample/venv/bin/uvicorn app_sample.main:app --host 127.0.0.1 --port 8000
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

| Line | Meaning |
|---|---|
| `[Unit]` | General information |
| `Description=` | Text for humans, shown in `status` and the journal |
| `After=` | Order only. It does not start those units. |
| `[Service]` | How to run the program |
| `User=` | Run without root rights |
| `WorkingDirectory=` | The folder the program runs in |
| `EnvironmentFile=` | Read variables (database URL) from a file, so no password is in the unit file |
| `ExecStart=` | The start command. Full path, because systemd does not activate the venv. |
| `Restart=on-failure` | Start again after an error or a kill |
| `[Install]` | Used by `enable`. It installs nothing. |
| `WantedBy=` | Which boot list `enable` adds the service to |

`app_sample` (underscore) is the Python package. `app-sample` (hyphen) is the service and folder name.

## 4. `start`, `enable`, `Restart=`

| Setting | When it matters | Runs now? | Runs after reboot? |
|---|---|---|---|
| `start` | Now | Yes | No |
| `enable` | At boot | No | Yes |
| `start` + `enable` | Both | Yes | Yes |
| `Restart=` | A running service stops | - | Does not decide this |

- `systemctl stop` does not trigger a restart.
- `Restart=` does not fix an error. It only tries again, and systemd gives up after several fast tries.

`enable` creates this symlink (the boot list):

```
/etc/systemd/system/multi-user.target.wants/app-sample.service -> /etc/systemd/system/app-sample.service
```

## 5. Commands

| Command | What it does |
|---|---|
| `sudo nano /etc/systemd/system/app-sample.service` | Edit the unit file (`Ctrl+O`, `Enter`, `Ctrl+X`) |
| `cat /etc/systemd/system/app-sample.service` | Show the file |
| `systemctl cat <unit>` | Show the unit file and its path |
| `sudo systemctl daemon-reload` | Read unit files again (needed after every edit) |
| `sudo systemctl start app-sample` | Start now |
| `sudo systemctl restart app-sample` | Stop and start again |
| `sudo systemctl enable app-sample` | Start at every boot |
| `systemctl status app-sample --no-pager` | Current state and main PID |
| `systemctl is-active app-sample` | `active`, `inactive` or `failed` |
| `systemctl is-enabled app-sample` | `enabled` or `disabled` |
| `sudo journalctl -u app-sample -n 20 --no-pager` | Last 20 log lines of this unit |
| `curl -i http://127.0.0.1:8000/health` | Ask the app and show the status code |
| `sudo kill -9 <PID>` | Stop a process immediately (crash test) |
| `sudo reboot` | Restart the server |

The order is always: **edit -> `daemon-reload` -> `restart`**.

## 6. Checking the app
`/health` returned `200` and `{"status":"ok"}`. This shows:

1. The app runs under systemd.
2. The `EnvironmentFile` was read.
3. The app connects to PostgreSQL.

`active` only means the process is running. `/health` shows that the app really answers. `503` means the app runs but cannot reach the database.

## 7. Reading the status

| Text | Meaning |
|---|---|
| `Active: active (running)` | Running |
| `Active: failed` | Not running, something went wrong |
| `Loaded: ... enabled / disabled` | Starts at boot or not |
| `preset: enabled` | Ubuntu's default policy, not the current state |
| `Main PID:` | Process number of the app |

## 8. Journal
The app writes JSON logs to **stdout**. Under systemd these lines go to the journal. The journal adds time, hostname, program and PID in front. Journal time was local time; the time inside my JSON is UTC.

## 9. Break tests

| Test | What happened | What I learned |
|---|---|---|
| `kill -9` | `status=9/KILL`, restarted with a new PID | `Restart=on-failure` works |
| Wrong `EnvironmentFile` path | `Result: resources`, the app never started | The journal shows the cause |
| Restart without `daemon-reload` | Old broken setting was still used | Reload after every edit |
| `reboot` | App started by itself | `enable` + `WantedBy=` work |

Error lines from the wrong path:

```
Failed to load environment files: No such file or directory
Start request repeated too quickly.
```

How I debug: `status` (is it broken?) -> `journalctl` (why?) -> fix -> `daemon-reload` -> `restart` -> `status`.

## 10. Ports and SSH tunnel
A **port** is a number that says which program on a computer gets the data.

| Port | Computer | Program | Visible from internet? |
|---|---|---|---|
| 8000 | Laptop | `ssh` (tunnel) | No |
| 22 | Server | `sshd` | Yes |
| 8000 | Server | My app | No |

Run on the laptop (WSL):

```bash
\ssh -L 8000:127.0.0.1:8000 myserver
```

- `-L` opens a local port and forwards it to the server.
- First `8000`: port on my laptop. `127.0.0.1:8000`: the target **as seen from the server**.
- `127.0.0.1` always means "this computer".

```
browser -> 127.0.0.1:8000 (laptop, ssh) == SSH, port 22 ==> server -> 127.0.0.1:8000 (app)
```

The tunnel works only while this SSH window is open. Close it with `exit`.
