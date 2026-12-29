# RHCSA — NTP Client Synchronization · Rocky Linux 9

## 1. Exam Question #09
On **Node1**, configure the system to synchronize its system time with the NTP server time.google.com and meet the gollowing requirements
   * Configure Node1 to use `time.google.com` as its only time source.
   * Ensure time synchronization is enable and active.
   * The configuration must persist across reboots.
   * Verify that the system clock is synchronized with the configured NTP server

---

## 2. Solution — Rocky Linux 9

### Step 1 — Check whether Chrony is installed

On **Node1**, switch to root.

```bash
su -
```

```bash
rpm -q chrony
```

If the package is missing, install it.

```bash
dnf install -y chrony
```

### Step 2 — Check the current settings

```bash
systemctl status chronyd --no-pager
timedatectl
getent hosts time.google.com
```

Confirm that the hostname resolves to an IP address. If `chronyd` is running, list the current time sources.

```bash
chronyc -N sources
```

### Step 3 — Make time.google.com the only time source

```bash
vi /etc/chrony.conf
```

1. Press **i**. Put `#` at the start of each active `pool`, `peer`, `refclock` or other `server` line.
2. Comment out `sourcedir /run/chrony-dhcp` if present. This prevents DHCP from adding other NTP servers. Check any additional source files for other servers.
3. Keep exactly one active line for Google. Leave unrelated settings unchanged.

```text
server time.google.com iburst
```

4. Press **Esc**, type `:wq` and press **Enter**.

### Step 4 — Check the configuration and start the service

```bash
chronyd -p | grep -E '^(server|pool|peer|refclock|sourcedir)[[:space:]]'
```

The only time server should be `server time.google.com iburst`. If an extra source appears, correct it before restarting. Enable the service at boot and load the saved configuration.

```bash
systemctl enable chronyd
systemctl restart chronyd
```

---

## 3. Verification

### Step 5 — Verify the service and the selected server

```bash
systemctl is-enabled chronyd
systemctl is-active chronyd
chronyc -N sources
```

The first two commands should return `enabled` and `active`. Look for **one source row** beginning with the following text.

```text
^* time.google.com
```

The `*` marks the selected source. The `-N` option shows the configured hostname. If you see `^?` just after restarting, wait a little and run the check again.

### Step 6 — Verify the system clock

```bash
timedatectl
chronyc tracking
```

Check these two lines in `timedatectl`.

```text
System clock synchronized: yes
              NTP service: active
```

In `chronyc tracking`, confirm that `Leap status` is `Normal`. An active service alone does not confirm that the clock has synchronized.

### Step 7 — Check persistence after a lab reboot

When ready, restart Node1.

```bash
reboot
```

Log back in and repeat Steps 5 and 6. Allow time for the network to come up and Chrony to select `time.google.com` again.

---

## 4. Troubleshooting — If the clock does not synchronize

```bash
ip -br -4 address
ip route
getent hosts time.google.com
journalctl -u chronyd -b -n 20 --no-pager
```

- **Wrong gateway** — Check the address after `default via` against your lab’s actual router. If it is wrong, use `nmtui` from the VM console to correct the active connection’s IPv4 gateway and reactivate the connection. Do not assume the gateway ends in `.1` or `.2`.
- **No address returned** — Check the DNS settings on Node1.
- **The source stays at `^?`** — Check that the network allows outgoing NTP requests on UDP port `123` and their replies. A successful ping alone does not verify NTP.

If `timedatectl` reports an inactive NTP service, run `timedatectl set-ntp true` and check `systemctl status chronyd`.

After correcting the problem, restart `chronyd` and repeat Steps 5 and 6.

```bash
systemctl restart chronyd
```
