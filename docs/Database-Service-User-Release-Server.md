# Week 5: Database, Service User, Release to the Server

Simple English notes. Everything here was done on a real VPS (Ubuntu 24.04, Python 3.12) and a home VM.
All user names, account names and host names are **made up**. Passwords never appear in these notes.

## 0. Made-up names used in this file

| Real thing | Name in these notes |
|---|---|
| My Linux user on the home VM | `vmuser` |
| My admin Linux user on the VPS (can use `sudo`) | `adminuser` |
| Linux user that runs the app (no login, no sudo) | `svcuser` |
| PostgreSQL role the app connects with | `dbuser` |
| PostgreSQL database for the app | `appdb` |
| SSH host alias for the VPS (in `~/.ssh/config` in WSL) | `myvps` |

`postgres` is a standard name (it exists in every PostgreSQL install), so I keep it.
`<PASSWORD>` always means a real secret that I never type into a chat or a repo.

---

## 1. The big picture

Goal of this block: run the app on the real server once, by hand, safely.

```
VM (home)            WSL (my PC)              VPS (rented server)
build the wheel  --> scp.exe  -->  copy  -->  scp  -->  /opt/app-sample/release
                                                        venv + libraries
                                                        PostgreSQL (127.0.0.1 only)
                                                        /etc/app-sample/app.env (password)
                                                        run as svcuser
```

The app needs five things on the server:

| Thing | Where | Why |
|---|---|---|
| PostgreSQL | whole server | stores the data |
| Linux user `svcuser` | users | runs the app with few rights |
| Program files | `/opt/app-sample` | code, venv, migrations |
| Settings and password | `/etc/app-sample/app.env` | the app reads the database address from here |
| Tables | inside `appdb` | made by Alembic |

---

## 2. Where am I? (four places)

Every command belongs to ONE place. Always check the place first.

| Place | What it is | How I know |
|---|---|---|
| **Windows PowerShell** | normal Windows terminal | Windows prompt |
| **WSL** | Ubuntu inside Windows | my WSL prompt |
| **VM** | VirtualBox Ubuntu (`vmuser`) | prompt with the VM name |
| **VPS** | the rented server | `hostname` prints the server name |

Command to check: `hostname` prints the name of the computer I am on. It changes nothing.

**Trap:** in my WSL, the word `ssh` is an alias for the Windows program `ssh.exe`. To use the Linux one I write `\ssh myvps`. The backslash only matters when an alias exists. `scp` has no alias, so plain `scp` is fine.

---

## 3. Concepts

### 3.1 Address and port: `127.0.0.1` vs `0.0.0.0`

A server has **addresses** (which door) and **ports** (which room behind the door).

| Address | Meaning | Who can connect |
|---|---|---|
| `127.0.0.1` | "this same computer" | only programs on the same server |
| `0.0.0.0` | "all addresses of this computer" | anyone who can reach the server (if the firewall allows) |
| `::1` | `127.0.0.1` in IPv6 | only the same computer |

Why it matters: PostgreSQL on `0.0.0.0` could be attacked from the internet. On `127.0.0.1` only the app on the same server can talk to it.

### 3.2 `ss -tln`: which programs wait for connections?

| Flag | Meaning |
|---|---|
| `ss` | shows network sockets |
| `-t` | only TCP |
| `-l` | only programs that **listen** (wait for connections) |
| `-n` | show numbers, not names |

Column notes (this part is from memory, but matched my output):
- `Local Address:Port` is where the program waits. This is the important column.
- `Recv-Q` = how many connections wait right now. `0` is normal.
- `Send-Q` = for a listening socket, the maximum waiting-line size set by the program (`4096` for SSH, `200` for PostgreSQL). Not important for daily work.
- `Peer Address 0.0.0.0:*` just means "from anywhere". It does NOT mean the program is public.

My result after installing PostgreSQL: `127.0.0.1:5432` and `[::1]:5432`. Good: local only.

### 3.3 Two kinds of users (this confused me, so remember it)

There are users in **two different layers**. They are separate things, even if they have the same name.

| | Linux user `postgres` | database role `postgres` | database role `dbuser` |
|---|---|---|---|
| Layer | Linux | PostgreSQL | PostgreSQL |
| Made by | package install (apt) | cluster creation (`initdb`) | me |
| Job | runs the PostgreSQL program, owns its files | superuser: can do everything in the database | the app's login |
| Rights | its own files | everything | only `appdb` |

Why not Linux root for PostgreSQL? If there is a bug, the attacker only gets the small rights of that user.
Why `dbuser` and not `postgres` for the app? **Least privilege**: if the app is hacked (e.g. SQL injection), only `appdb` is in danger, not all databases. This limits the damage; it does not remove it.

### 3.4 Peer authentication and `sudo -u postgres`

PostgreSQL has several ways to ask "who are you?". Over the local socket it uses **peer**: it asks Linux which Linux user opened the connection. If the Linux name equals the database role name, no password is needed.

- `psql -U postgres` as `adminuser` fails (names differ).
- `sudo -u postgres psql` works: `sudo -u postgres` makes the Linux user `postgres` for this one command.

When the app connects with `-h localhost` it uses the **network** and needs a password. My server log showed this rule (`pg_hba.conf`): `host all all 127.0.0.1/32 scram-sha-256`.

- `pg_hba.conf` = file with rules: who may connect, from where, with which method.
- `scram-sha-256` = password method; the password is proven with a challenge, not sent in clear text.

### 3.5 Service user (`svcuser`)

A Linux user with one job: run the app. No login, no sudo, no home folder.

Why not my own user? My user has `sudo`. If the app is hacked, the attacker would act as me and could reach the whole server. As `svcuser` the attacker only gets what `svcuser` may touch.

| Run the app as | If the app is hacked, the attacker has |
|---|---|
| `adminuser` | my SSH key, my files, `sudo` (the whole server) |
| `svcuser` | only the files `svcuser` may read |

### 3.6 `/opt` and `/etc`

| Folder | Used for |
|---|---|
| `/usr`, `/bin` | programs installed by the system (apt) |
| `/etc` | **settings** |
| `/opt` | programs I install myself |
| `/var` | data that changes while running |

Program files go to `/opt/app-sample`. Settings and password go to `/etc/app-sample`.
Why separate: a new app version replaces the program folder, but the settings must stay; and the password needs stricter rules than the code.

### 3.7 File permissions

`ls -l` shows: type, three groups of rights (owner, group, others), owner name, group name.

```
-rw-r----- 1 root svcuser 112 ... app.env
```
- `-` normal file (`d` = directory)
- `rw-` owner (root): read + write
- `r--` group (svcuser): read only
- `---` others: nothing

Numbers: read = 4, write = 2, execute = 1. So `640` = `rw-` `r--` `---`; `750` = `rwx` `r-x` `---`.

| Command | Meaning |
|---|---|
| `chown root:svcuser FILE` | owner = root, group = svcuser |
| `chmod 640 FILE` | set exact rights |
| `chmod -R g-w DIR` | `-R` all inside; `g` group; `-` remove; `w` write |
| `chmod -R g+rX,o-rwx DIR` | give group read (`X` = execute only for folders), remove all from others |

**Execute (`x`) on a folder** means "may enter it / pass through it". To reach `/opt/app-sample/release/file`, the user needs `x` on every folder on the path. Without it: `Permission denied`, even if the file itself is readable.

### 3.8 The env file (`app.env`)

A file with settings, here `DATABASE_URL=postgresql+psycopg://dbuser:<PASSWORD>@localhost:5432/appdb`.
Why: a password must not be in code or in Git.
Rights `root:svcuser 640`: root can change it; the app can only read; nobody else can see it.
The app does **not** change this file. New items go into the **database**, not into this file.

### 3.9 Library, `pip`, `venv`

- **Library**: code written by others that my app uses (fastapi, sqlalchemy ...).
- **pip**: the tool that downloads and installs libraries from the internet (PyPI).
- **venv**: a folder with its own Python and its own `pip`. Libraries installed by that `pip` go only into that folder. Without a venv they mix with the system's Python and can break system tools.

My venv `/opt/app-sample/venv` contains:
`bin/` (python, pip, alembic, uvicorn), `lib/` (the libraries), `pyvenv.cfg`.

**`activate`** is only a shortcut: it puts `venv/bin` first in `PATH` so I can type `pip` instead of the long path. It is **not needed** if I type the full path:

```
/opt/app-sample/venv/bin/pip
```

That `pip` lives inside the venv, so it installs into the venv, activated or not.
Why I use full paths here: my commands run with `sudo` or as another user (`svcuser`), and `sudo` normally ignores my terminal's `PATH` (from memory; Ubuntu default). Later systemd will also use the full path because nobody can type `activate` there.

### 3.10 Wheel, `pip freeze`, constraints (`-c`)

- **Wheel** (`.whl`): the ready-to-install package of the app, built in week 4. The Python code is inside it. The libraries are NOT inside; `pip` downloads them when installing.
- **Version**: a number like `0.165.0`. Libraries get new versions over time.
- `pyproject.toml` lists libraries **without** versions, so plain `pip install` would take the newest ones, which I never tested.
- **`pip freeze`**: prints **everything** installed in the venv, with exact versions. So `requirements.lock` also had my dev tools (pytest, build, pip_audit ...): 54 lines, not only the app's libraries.
- **`-c FILE`** (constraints): "when you choose a version of a library, use the one in this file". It does NOT install anything by itself. `-r FILE` is different: it installs everything listed.

Result on the server: 22 packages installed (app + 21 libraries), no pytest, no build, no pip_audit. Exactly what I wanted.

Special lines in a lock file that can cause problems (tested): a line starting with `-e` (editable) makes `pip install -c` fail with "Editable requirements are not allowed as constraints". A line like `name @ file:///home/...` points to a path that does not exist on the server (it fails with `-r`). My file had none of these (`grep` printed nothing).

### 3.11 Migrations (Alembic)

A migration is a file that describes one change of the database structure. `alembic upgrade head` runs all migrations not yet run, in order. Alembic notes the last one in the table `alembic_version`.
Without it: the database is empty and `/items` fails.
Migrations are NOT in the wheel (week 4 decision), so a small bundle travels too: `alembic.ini` + `migrations/` (+ `requirements.lock`).

### 3.12 Database vs table

```
PostgreSQL (program)
└── database appdb
    ├── table items            (the app's data)
    └── table alembic_version  (Alembic's notebook)
```
`alembic_version` is a **table**, not a database. `\dt` lists tables of the database I am connected to.

### 3.13 `__pycache__`

Python translates `.py` files into faster `.pyc` bytecode and stores them in `__pycache__`. It is only a cache; Python rebuilds it when missing. The `.pyc` name contains the Python version (`cpython-312`), so a cache from another Python version is useless. I do not copy it to the server.

### 3.14 Two kinds of failure

| What I see | Meaning |
|---|---|
| `curl: (7) Failed to connect` | nothing listens on that port: the program is not running |
| `HTTP 503` | the program runs, but reports a problem (here: database not reachable) |

### 3.15 Logs: two sides

When the app says only "database check failed", the **reason** is in the other log:
1. App log: what broke.
2. PostgreSQL log (`/var/log/postgresql/postgresql-16-main.log`): why (`password authentication failed for user "dbuser"`).

---

## 4. Shell syntax that appeared

| Syntax | Meaning |
|---|---|
| `NAME=value` | make a shell variable (no spaces around `=`) |
| `NAME=$(command)` | run the command, store its output in the variable (nothing printed) |
| `echo ${#NAME}` | print the **length** of the value, not the value |
| `NAME="$X" command` | give the variable to that one command only (no `;` between them) |
| `NAME="$X"; command` | with `;` these are two separate commands; the variable is NOT passed on |
| `;` | end of a command, next one follows |
| `&&` | run the next command only if the previous worked |
| `\|\|` | run the next command only if the previous failed |
| `\|` | send the output of the left command to the right one |
| `bash -c '...'` | run the text in quotes as commands in a new bash. **`-c` means different things in different programs** (in `pip` it means constraints) |
| `set -a` / `set +a` | everything set between them is passed on to programs I start |
| `source FILE` | read the file's lines as commands (makes `DATABASE_URL`) |
| `${NAME/old/new}` | replace the first `old` in the value with `new` (`*` = any characters) |
| `<IP>` in notes | a placeholder. Never type the `<` and `>` |

---

## 5. Commands in order, with the reason

### 5.1 Look before changing (VPS)
```bash
ss -tln
```
Why: to see which ports are open before I install anything, to compare afterwards.

### 5.2 Install PostgreSQL (VPS)
```bash
sudo apt update              # refresh the package list (installs nothing)
sudo apt install postgresql  # install the database
pg_lsclusters                # check: status "online", port 5432
ss -tln                      # check: 127.0.0.1:5432 only
```

### 5.3 Create the DB role and database (VPS)
```bash
PGPASS=$(openssl rand -hex 24)
echo ${#PGPASS}                                                   # prints 48 (the length)
sudo -u postgres psql -c "CREATE ROLE dbuser LOGIN PASSWORD '$PGPASS';"
sudo -u postgres psql -c "CREATE DATABASE appdb OWNER dbuser;"
sudo -u postgres psql -c "\du" -c "\l"
```
| Part | Meaning |
|---|---|
| `PGPASS` | my own label for the variable |
| `openssl rand -hex 24` | 24 random bytes shown as 48 hex characters (hex avoids `@` or `/` that break the address) |
| `-c "..."` (psql) | run one SQL command and quit |
| `CREATE ROLE ... LOGIN PASSWORD` | database user that can log in |
| `OWNER dbuser` | `dbuser` may create tables in `appdb` |
| `\du`, `\l` | list roles, list databases |

`dbuser` shows **no attributes** in `\du`: a normal user (not superuser, cannot create roles or databases). That is the least privilege I wanted.

Test the password login:
```bash
PGPASSWORD="$PGPASS" psql -h localhost -U dbuser -d appdb -c "SELECT current_user;"
```
`PGPASSWORD` is the **official** name that `psql` reads (I cannot rename it); `PGPASS` is my own label. `-h localhost` = use the network (password), not peer. Expected: `dbuser`.

### 5.4 Create the Linux service user (VPS)
```bash
sudo adduser --system --group --no-create-home --shell /usr/sbin/nologin svcuser
id svcuser
```
`--system` service account; `--group` make a group with the same name; `--no-create-home` no home folder; `--shell /usr/sbin/nologin` nobody can log in as this user. `id` shows its numbers and groups (only its own group, no sudo).

### 5.5 Folders and the settings file (VPS)
```bash
sudo mkdir -p /opt/app-sample /etc/app-sample
echo "DATABASE_URL=postgresql+psycopg://dbuser:${PGPASS}@localhost:5432/appdb" | sudo tee /etc/app-sample/app.env > /dev/null
sudo chown root:svcuser /etc/app-sample/app.env
sudo chmod 640 /etc/app-sample/app.env
ls -l /etc/app-sample/app.env
```
- `mkdir -p`: make folders; no error if they exist.
- `sudo tee FILE`: write into a root-owned place. (`sudo echo ... > FILE` would fail, because the `>` is opened by my own user, not by sudo.)
- `> /dev/null`: do not print the password on screen.
- `ls -l` shows owner and rights but **not** the content. Expected `-rw-r----- 1 root svcuser`.

Check who can read (VPS):
```bash
sudo -u svcuser test -r /etc/app-sample/app.env && echo "svcuser: CAN read"
test -r /etc/app-sample/app.env || echo "my user: CANNOT read"
```
`test -r FILE` answers "may this user read it?" without printing anything.

### 5.6 Build and bundle (VM)
```bash
cd ~/app-sample
git status                          # clean? the wheel must come from committed code
git log --oneline -3
git tag
source .venv/bin/activate
rm -rf dist                         # remove old builds
python -m build
ls dist/                            # app_sample-0.2.0-py3-none-any.whl
grep -n -i -A12 "dependencies" pyproject.toml
tar --exclude='__pycache__' -czf /tmp/app-bundle.tar.gz alembic.ini migrations requirements.lock
tar -tzf /tmp/app-bundle.tar.gz     # list the content without extracting
```
`grep -n -i -A12`: `-n` line numbers, `-i` ignore case, `-A12` also show 12 lines after each match. I used it to check that `alembic` is a dependency (it is).
`tar` flags: `-c` create, `-x` extract, `-t` list, `-z` gzip, `-f` file name.

### 5.7 VM to WSL to VPS
In **WSL**, `127.0.0.1` means WSL itself, but VirtualBox opened port 2222 on **Windows**. So plain `scp -P 2222 ...127.0.0.1` fails with "Connection refused". Fix: call the Windows program from WSL:

```bash
# WSL
mkdir -p ~/release && cd ~/release
scp.exe -P 2222 vmuser@127.0.0.1:/tmp/app-bundle.tar.gz .
scp.exe -P 2222 vmuser@127.0.0.1:app-sample/dist/app_sample-0.2.0-py3-none-any.whl .
ls -l
scp app-bundle.tar.gz app_sample-0.2.0-py3-none-any.whl myvps:/tmp/
```
- `scp` = copy files over SSH. **`-P` (capital) is the port in scp**; lowercase `-p` means "keep file times" and made it treat `2222` as a file name.
- In `ssh` it is the opposite: lowercase `-p` is the port.
- `.exe` in WSL runs the Windows program (WSL can start Windows programs). So `127.0.0.1` means Windows, where VirtualBox listens.
- `myvps:` is the alias from `~/.ssh/config`, so no port or key option is needed.
- `/tmp` first, because my admin user cannot write into `/opt/app-sample`.

### 5.8 Move and unpack on the VPS
```bash
sudo mkdir -p /opt/app-sample/release
sudo mv /tmp/app_sample-0.2.0-py3-none-any.whl /tmp/app-bundle.tar.gz /opt/app-sample/release/
cd /opt/app-sample/release
sudo tar -xzf app-bundle.tar.gz
ls -l
```
Surprise: the unpacked files had owner `adminuser`, not root. Reason: `tar` stores the owner number (1000) from the VM. As root, `tar` restores it; no user `vmuser` exists on the VPS, so it used the number 1000, which is `adminuser` there. (Explanation from memory; it matched what I saw.)

### 5.9 Fix owner and rights (VPS)
```bash
sudo chown -R root:svcuser /opt/app-sample
sudo chmod -R g+rX,o-rwx /opt/app-sample
sudo chmod -R g-w /opt/app-sample
sudo ls -lR /opt/app-sample/release     # -R = list sub folders too
```
Why the third command: `g+rX` only **adds** rights. `tar` had kept the VM's `664/775` rights, so the group still had **write**. We want `svcuser` to only **read** the code, because migrations are Python code: if `svcuser` could change them, the next `alembic upgrade` would run an attacker's code with database access.
Proof from my own output: when the folder was still group-writable, `alembic` (run as `svcuser`) created `__pycache__` folders owned by `svcuser`. I removed them:
```bash
sudo rm -r /opt/app-sample/release/migrations/__pycache__ /opt/app-sample/release/migrations/versions/__pycache__
```
`rm` has no trash can. `-r` removes a folder with its content. I wrote the two full paths so nothing else can be deleted by mistake.
Final state: everything `root:svcuser`, files `640`, folders `750`.

### 5.10 venv and install (VPS)
```bash
python3 --version                         # 3.12.3 (my VM has 3.14)
sudo apt install python3-venv             # the venv module is a separate package on Ubuntu
sudo python3 -m venv /opt/app-sample/venv
sudo wc -l /opt/app-sample/release/requirements.lock           # 54 lines
sudo grep -c -i -E "^-e|app.sample| @ " /opt/app-sample/release/requirements.lock   # 0 problem lines
sudo /opt/app-sample/venv/bin/pip install -c /opt/app-sample/release/requirements.lock /opt/app-sample/release/app_sample-0.2.0-py3-none-any.whl
```
- `sudo` for the venv, because `svcuser` must NOT be able to write there.
- `wc -l` counts lines. `grep -c` counts matching lines; `^` = start of line, `|` = or (needs `-E`), `.` = any one character.
- **`grep` prints nothing when it finds nothing.** Silence here is the good result.
- Install result: `Successfully installed ... app-sample-0.2.0` (22 packages).

### 5.11 Create the tables (VPS)
```bash
sudo -u svcuser bash -c 'set -a; source /etc/app-sample/app.env; set +a; cd /opt/app-sample/release && /opt/app-sample/venv/bin/alembic upgrade head'
sudo -u postgres psql -d appdb -c "\dt"
```
Why each piece:
- `sudo -u svcuser`: same identity as the real app; also proves it can read the settings.
- `bash -c`: `sudo -u` applies to ONE command, but I need several as `svcuser`.
- `set -a; source ...; set +a`: puts `DATABASE_URL` into the environment so `alembic` can see it (without it: `KeyError`).
- `cd ...release`: Alembic looks for `alembic.ini` in the current folder.
- Output: two lines `Running upgrade -> ... create items` and `... add done to items`.
- `\dt` result: tables `alembic_version` and `items`, owner `dbuser`. `-d appdb` = connect to that database.

### 5.12 Run the app by hand (VPS)
Terminal 1:
```bash
sudo -u svcuser bash -c 'set -a; source /etc/app-sample/app.env; set +a; /opt/app-sample/venv/bin/uvicorn app_sample.main:app --host 127.0.0.1 --port 8000'
```
It does not give the prompt back: it is running. `app_sample.main:app` = in module `app_sample.main`, the object named `app`. `--host 127.0.0.1` = local only.

Terminal 2 (new WSL window, then `\ssh myvps`):
```bash
curl -i localhost:8000/health
```
`-i` also shows the status line. Result: `HTTP/1.1 200 OK` and `{"status":"ok"}`.
The log in terminal 1: two JSON lines from the app (`health checked`, `request` with path, status, duration) and one plain uvicorn line.
Stop with `Ctrl+C` (graceful shutdown). Then `curl` gives `Failed to connect`.

### 5.13 Break it on purpose: wrong password (VPS)
```bash
sudo -u svcuser bash -c 'set -a; source /etc/app-sample/app.env; set +a; DATABASE_URL="${DATABASE_URL/dbuser:*@/dbuser:WRONGPASS@}"; /opt/app-sample/venv/bin/uvicorn app_sample.main:app --host 127.0.0.1 --port 8000'
```
The real file is **not** changed; only the memory copy for this run. The app starts normally (it connects to the database only on the first request). Then `curl -i localhost:8000/health` gives `503` and `{"status":"error"}`, and the app log says `database check failed` (no reason).
Reason is in the database log:
```bash
sudo tail -n 6 /var/log/postgresql/postgresql-16-main.log
```
`FATAL: password authentication failed for user "dbuser"` and `DETAIL: ... pg_hba.conf line 125 ... scram-sha-256`.
Stop the broken app with `Ctrl+C`.

---

## 6. Mistakes and lessons

| What went wrong | Lesson |
|---|---|
| `scp -p 2222` (lowercase) | In `scp` the port flag is `-P`. `ssh` uses `-p`. |
| `scp -P 2222 ...127.0.0.1` from WSL: refused | `127.0.0.1` is different in WSL and in Windows. Use `scp.exe`. |
| Typed `<IP>` with the `<` `>` signs | They are placeholders; the shell reads them as redirection. |
| Files unpacked as owner `adminuser` | `tar` restores the owner number from the archive when run as root. |
| `chmod g+rX` left group write | `+` only adds. Remove with `g-w` and verify with `ls -lR`. |
| `__pycache__` owned by `svcuser` | A writable folder lets the service user create files. |
| "No output" from `grep` | Silence means "not found". Use `grep -c` to see a number. |
| App log did not show the reason | Read the database log too. |

## 7. Checklist: verify every claim with a command

| Claim | Command (VPS) | Expected |
|---|---|---|
| Database is local only | `ss -tln` | `127.0.0.1:5432` and `[::1]:5432` |
| Database is running | `pg_lsclusters` | `online` |
| Role has no special rights | `sudo -u postgres psql -c "\du"` | `dbuser` with empty attributes |
| `svcuser` cannot log in or sudo | `id svcuser` | only its own group |
| Settings file is private | `ls -l /etc/app-sample/app.env` | `-rw-r----- root svcuser` |
| Code is read-only for the service user | `sudo ls -lR /opt/app-sample/release` | no `w` in the group part |
| Libraries are in the venv | `sudo /opt/app-sample/venv/bin/pip list` | fastapi, alembic ... no pytest |
| Tables exist | `sudo -u postgres psql -d appdb -c "\dt"` | `items`, `alembic_version` |
| App is healthy | `curl -i localhost:8000/health` | `200` |

## 8. Questions

1. What travels to the server (wheel, bundle) and why not the whole project?
2. Why does the app run as `svcuser` and not as my own user?
3. Why is the password in `/etc/app-sample/app.env`, and what does `640` with `root:svcuser` mean?
4. Why do I call `/opt/app-sample/venv/bin/pip` with the full path?
5. What is the difference between `curl: (7) Failed to connect` and `HTTP 503`?
6. If the app says "database check failed", which two logs do I read and in which order?
7. What is the difference between the database `appdb`, the role `dbuser`, and the Linux user `svcuser`?
8. What does `-c` mean in `pip install -c FILE`, and how is it different from `-r`?
9. Why does `x` on a folder matter, and what is `640` as numbers?
10. Why is `127.0.0.1` safe and `0.0.0.0` not (by itself)?