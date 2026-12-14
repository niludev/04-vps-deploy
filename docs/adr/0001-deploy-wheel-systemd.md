# ADR-0001: Deploy as a wheel under systemd as a non-root user

## Status
Accepted, 2026-12-14

## Context
I need to run app-sample (a small API with PostgreSQL) on one VPS.
It must start after a reboot, restart after a crash, and not run as root.

## Options considered
1. Clone the repo and run from source: simple, but the server gets all the source and it is less clear which version runs.
2. Wheel + venv + systemd: a versioned package with its own dependencies, but more steps by hand.
3. Docker: same environment everywhere, but I have not learned it yet (week 6).

## Decision
Option 2. systemd runs the app as the user appsvc, which has no login and no sudo.

## Consequences
- Good: known version, automatic restart, logs in the journal, limited rights.
- Bad: deploy is manual, and migrations are not in the wheel, so they are copied separately.
- Later: review this decision when I learn Docker.