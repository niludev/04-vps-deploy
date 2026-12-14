# Security

## Checked

| Area | Check | Result |
|---|---|---|
| SSH settings | `sudo sshd -T` | Root login off, password login off, key login on |
| SSH test | Login with password only | `Permission denied (publickey)` |
| SSH test | Login as root | `Permission denied (publickey)` |
| Firewall | `sudo ufw status verbose` | Incoming denied by default, only 22/tcp allowed |
| fail2ban | Ban and unban test | Works for the `sshd` jail |
| Database | `ss -tln` | PostgreSQL listens only on localhost (5432) |
| App | Start command and log | Listens only on `127.0.0.1:8000` |
| Secrets | `ls -l` on the env file | `root:appsvc`, mode `640` |

## Done
- Key-only SSH, root login disabled.
- ufw enabled.
- fail2ban: 3 tries in 10 minutes, ban for 1 hour.
- The app runs as a system user without login or sudo.
- The database password is only on the server, outside the repo.

## Left on purpose
- No HTTPS: the app is reached only through an SSH tunnel.
- The app is not public.
- No authentication on the endpoints: this must change before the app becomes public.
- Automatic updates: I did not configure or check them.
