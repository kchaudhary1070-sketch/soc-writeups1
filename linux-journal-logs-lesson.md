# Linux Journal Logs: Day 1 Lessons

**Focus:** Linux user identity, groups, and reading systemd journal logs
**Environment:** Kali Linux in VirtualBox (lab only, personal data removed)

---

## 1. Identity and groups

| Command | Purpose | What to look for |
|---|---|---|
| `whoami` | Shows the current username | Confirms which account is logged in |
| `id` | Shows UID, GID and group memberships | Privilege-related groups |

**Key groups observed:**
- `adm` (GID 4): read access to system logs. Important for log analysis.
- `sudo` (GID 27): allows running commands as root with `sudo`.

**SOC relevance:** Group membership decides who can read logs and who can run privileged commands. Reviewing these is part of access-control checks.

---

## 2. Log locations

- `/var/log/` holds most log files and folders.
- On this system, `auth.log` did not exist. Logs are stored in the **systemd journal** (`/var/log/journal/`).
- `/var/log/journal/` contains a folder named after the machine ID. Machine IDs are not shared in this write-up.
- The `dpkg.log` file records software installation and removal, which helps answer "what changed on this system?"

---

## 3. Reading the journal

```bash
sudo journalctl -n 10 --no-pager     # last 10 entries, printed without a pager
sudo journalctl _COMM=sudo --no-pager   # entries from the sudo command
```

**Sudo audit entries** show:
- The user who ran the command (`knew`, shown as `analyst` here)
- The terminal (TTY) and working directory
- The target user (`USER=root`)
- Session open and close events

---

## 4. Log analysis example (sanitized)

**Sample log line:**
```
Dec 29 17:56:55 kali gnome-keyring-daemon[970]: unable to initialize slot; master password may be incorrect
```

**Analysis:**
- **Timestamp:** when the event happened
- **Host:** `kali`, the machine that logged it
- **Process:** `gnome-keyring-daemon`, the GNOME password store
- **PID:** `970`, the process ID
- **Message:** keyring unlock failed, most likely due to a wrong keyring password

**Verdict:** Informational, local, single event. Not an attack.

**What would raise concern:** repeated failures from an unknown source, at unusual hours, or across multiple accounts.

---

## 5. Key takeaways

1. `whoami` and `id` confirm who is logged in and what they can access.
2. Journal logs are the main log source on this system when `auth.log` is missing.
3. Every log line has a timestamp, host, process, PID and message. Analysis starts with these fields.
4. A single failure is usually normal. Patterns and sources decide whether it needs investigation.

---

## Next steps
- Day 2: Failed login investigation
- Practice: generate a controlled failed `sudo` or `su` attempt and locate it in the journal
