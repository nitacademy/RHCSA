# RHCSA Practice Question 1 — Network Configuration

**Rocky Linux 9 · Node 1**

## Part 1 — Question

You are logged in to **Node 1**. Determine the system’s current local network configuration. Identify the default network interface (`ensXXX` stands for its actual name) and configure it to meet all four requirements.

**1. Configure a static IPv4 address**

- Use an IP address on the current network with a host ID of `50`.
- Set the netmask to `255.255.255.0`.
- Use a default gateway on the same network with a host ID of `1`.

**2. Configure DNS**

- Set the DNS server to `8.8.8.8`.
- Set the DNS search domain to `example.local`.

**3. Set the hostname**

Set the system hostname to `rhel-node1.example.com`.

**4. Apply and save the configuration**

Ensure the network configuration takes effect immediately and remains active after every reboot.

---

## Part 2 — Solution

### Step 1 — Switch to root on Node 1

Open a terminal in the VM console so you can reconnect the network without losing access.

```bash
su -
```

### Step 2 — Identify the default network interface

```bash
ip a
ip route
nmcli connection show --active
```

Find the device after `dev` in the `default` route. Match it to the **DEVICE** column and note the connection **NAME**.

**Example** — If the current address is `172.16.13.143/24`, the new address is `172.16.13.50/24` and the gateway is `172.16.13.1`. For a different `/24` network, use its first three octets throughout the remaining steps.

### Step 3 — Open NetworkManager

```bash
nmtui
```

### Step 4 — Set a static IPv4 address

1. Select **Edit a connection**.
2. Select the connection from Step 2 and choose **Edit**.
3. Change **IPv4 CONFIGURATION** from **Automatic** to **Manual** and select **Show**.
4. Enter the following settings. Include `/24` in the address for the subnet mask `255.255.255.0`.

| Field | Value |
|---|---|
| Addresses → Add | `172.16.13.50/24` |
| Gateway | `172.16.13.1` |
| DNS servers → Add | `8.8.8.8` |
| Search domains → Add | `example.local` |
| Automatically connect | Checked `[X]` |

Select **OK**, then **Back**.

### Step 5 — Apply the changes immediately

1. Select **Activate a connection**.
2. Select the same connection and choose **Deactivate**.
3. Choose **Activate** and confirm that `*` appears beside the connection.
4. Select **Back**.

### Step 6 — Set the hostname

1. Select **Set system hostname**.
2. Enter `rhel-node1.example.com`.
3. Select **OK**, confirm the change, then select **Quit**.

### Step 7 — Check the IPv4 address and subnet mask

```bash
ip a
```

Look for `172.16.13.50/24` on the default interface.

### Step 8 — Check the default gateway

```bash
ip route
```

Look for `default via 172.16.13.1`.

### Step 9 — Verify the current and saved hostname

```bash
hostname
cat /etc/hostname
```

Both commands should show `rhel-node1.example.com`.

### Step 10 — Verify the DNS settings

```bash
cat /etc/resolv.conf
```

Check for these entries.

```text
search example.local
nameserver 8.8.8.8
```

### Step 11 — Check NetworkManager

```bash
systemctl status NetworkManager
systemctl is-enabled NetworkManager
systemctl is-active NetworkManager
```

The last two commands should return `enabled` and `active`. If either check fails, run the following command.

```bash
systemctl enable --now NetworkManager
```

### Step 12 — Verify the settings after a reboot (optional)

When you are ready to restart the lab VM, run the following command.

```bash
reboot
```

Log back in and confirm that the settings from Steps 7–11 are unchanged.

```bash
ip a
ip route
hostname
cat /etc/resolv.conf
systemctl is-enabled NetworkManager
systemctl is-active NetworkManager
```
