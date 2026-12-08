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