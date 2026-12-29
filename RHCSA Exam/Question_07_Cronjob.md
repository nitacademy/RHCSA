# Exam Question #7 — Scheduling a User Cron Job

**Rocky Linux 9 · Node1**

## The Exam Question

On **Node1**, perform the following tasks as the user `bruce`.

1. Create a cron job that runs every day at **12:45 a.m.**
2. Use `echo` to print the exact message `EX 200 practice test`.
3. Ensure the job remains scheduled and runs as expected after a reboot.
4. Use Bruce’s personal crontab. Do not create a script or file in `/etc/cron.d/`.

---

## Solution

### 1. Check the cron service on Node1

Switch to root for the service checks. Confirm that the `bruce` account from Question 4 exists.

```bash
su -
```

```bash
id bruce
rpm -q cronie
```

If `cronie` is missing, install it.

```bash
dnf install -y cronie
```

Start `crond`, enable it at boot and check the system’s local time.

```bash
systemctl enable --now crond
timedatectl
```

### 2. Switch to Bruce’s account

```bash
su - bruce
```

```bash
whoami
type -P echo
crontab -l
```

Expect `bruce` and `/usr/bin/echo`. The message `no crontab for bruce` is normal if this is his first job.

### 3. Edit Bruce’s personal crontab

```bash
EDITOR=vi crontab -e
```

Press **i** and add the following line once. Keep any existing jobs. Enter this line in the editor, not at the shell prompt.

```cron
45 0 * * * /usr/bin/echo "EX 200 practice test"
```

Press **Esc**, type `:wq` and press **Enter**.

| Minute | Hour | Day of month | Month | Day of week |
|---|---|---|---|---|
| `45` | `0` | `*` | `*` | `*` |

**Remember** — `45 0` means 12:45 a.m. in Node1’s local time. `45 12` means 12:45 p.m. The three stars make the job run daily. Omit the username because this crontab already belongs to `bruce`.

---

## Verification

### 4. Check the saved entry and the message

While still logged in as `bruce`, list the schedule and run the command by itself.

```bash
crontab -l
/usr/bin/echo "EX 200 practice test"
```

The saved job should start with `45 0 * * *`. The second command should print this line.

```text
EX 200 practice test
```

### 5. Verify the service and saved schedule as root

Leave Bruce’s shell to return to root.

```bash
exit
```

```bash
systemctl is-enabled crond
systemctl is-active crond
crontab -u bruce -l
```

Expect `enabled`, `active` and the saved entry. To verify persistence after a lab reboot, log back in as root and repeat these three checks.

### 6. Check whether cron launched the job

After the next 12:45 a.m., run this as root.

```bash
journalctl -u crond --since today --no-pager | grep -F '(bruce) CMD' | grep -F 'EX 200 practice test'
```

Look for Bruce’s command at `00:45`. The log records the command launch. The scheduled message does not appear in your open terminal. If the journal is empty, check `/var/log/cron` if available.

```bash
grep -F '(bruce) CMD' /var/log/cron | grep -F 'EX 200 practice test'
```

---

## Optional lab test — Check the job in one minute

1. As root, run `crontab -u bruce -e`. Temporarily replace only the five time fields of this job with `* * * * *`. Save and exit.
2. Wait until the next minute begins. Check the log in Step 6 for the new timestamp.
3. **Restore the daily schedule immediately**, even if the log entry is missing. Run `crontab -u bruce -e` again and save the original line.

```cron
45 0 * * * /usr/bin/echo "EX 200 practice test"
```

Run `crontab -u bruce -l` one last time. Confirm that this job appears once at `45 0 * * *` and that no every-minute test copy remains.
