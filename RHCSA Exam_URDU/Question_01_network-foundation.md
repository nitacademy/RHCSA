# RHCSA Mashqi Sawal 1 — Network Configuration

**Rocky Linux 9 · Node 1**

## Hissa 1 — Sawal

Aap **Node 1** par log in hain. Pehle system ki maujooda local network configuration maloom karein. Phir default network interface ka asal naam maloom karein. Sawal mein `ensXXX` usi interface ko zahir karta hai. Neeche di gayi chaaron hidayaat par amal karein.

**1. Static IPv4 address configure karein**

- Maujooda network mein aisa IP address istemal karein jis ki host ID `50` ho.
- Netmask `255.255.255.0` set karein.
- Default gateway ke liye isi network ka aisa IP address istemal karein jis ki host ID `1` ho.

**2. DNS configure karein**

- DNS server `8.8.8.8` set karein.
- DNS search domain `example.local` set karein.

**3. Hostname set karein**

System ka hostname `rhel-node1.example.com` set karein.

**4. Configuration laagu aur save karein**

Yaqeeni banayein ke network configuration foran laagu ho jaye aur har reboot ke baad bhi barqarar rahe.

---

## Hissa 2 — Hal (Solution)

### Qadam 1 — Node 1 par root user ban jaayen

VM ke console mein terminal kholen taake network band karne par bhi aap system istemal kar saken.

```bash
su -
```

### Qadam 2 — Default network interface maloom karein

```bash
ip a
ip route
nmcli connection show --active
```

`default` route mein `dev` ke baad device ka naam dekhein. **DEVICE** column mein wohi device dhoondein aur **NAME** column se connection ka naam likh lein.

**Misaal** — Agar maujooda IP address `172.16.13.143/24` hai to naya address `172.16.13.50/24` aur gateway `172.16.13.1` hoga. Agar aap ka `/24` network mukhtalif hai to baqi tamam qadmon mein apne network ke pehle teen hisse istemal karein.

### Qadam 3 — NetworkManager kholen

```bash
nmtui
```

### Qadam 4 — Static IPv4 address set karein

1. **Edit a connection** chunein.
2. Qadam 2 mein jo connection likha tha, usay chunein aur **Edit** par jaayen.
3. **IPv4 CONFIGURATION** mein **Automatic** ki jagah **Manual** chunein aur **Show** par Enter dabayen.
4. Neeche di gayi settings darj karein. Subnet mask `255.255.255.0` ke liye IP address ke saath `/24` zaroor likhein.

| Field | Kya darj karein |
|---|---|
| Addresses → Add | `172.16.13.50/24` |
| Gateway | `172.16.13.1` |
| DNS servers → Add | `8.8.8.8` |
| Search domains → Add | `example.local` |
| Automatically connect | Nishan lagayen `[X]` |

**OK** chunein, phir **Back** par jaayen.

### Qadam 5 — Nayi settings foran laagu karein

1. **Activate a connection** chunein.
2. Wohi connection chunein aur **Deactivate** par Enter dabayen.
3. **Activate** par Enter dabayen aur dekhein ke connection ke saath `*` aa gaya hai.
4. **Back** chunein.

### Qadam 6 — Hostname set karein

1. **Set system hostname** chunein.
2. `rhel-node1.example.com` likhein.
3. **OK** chunein, tabdeeli ki tasdeeq karein aur phir **Quit** chunein.

### Qadam 7 — IPv4 address aur subnet mask check karein

```bash
ip a
```

Default interface par `172.16.13.50/24` nazar aana chahiye.

### Qadam 8 — Default gateway check karein

```bash
ip route
```

Output mein `default via 172.16.13.1` nazar aana chahiye.

### Qadam 9 — Maujooda aur save kiya hua hostname check karein

```bash
hostname
cat /etc/hostname
```

Dono commands ka output `rhel-node1.example.com` hona chahiye.

### Qadam 10 — DNS settings check karein

```bash
cat /etc/resolv.conf
```

Dekhein ke yeh dono entries maujood hain.

```text
search example.local
nameserver 8.8.8.8
```

### Qadam 11 — NetworkManager ka status check karein

```bash
systemctl status NetworkManager
systemctl is-enabled NetworkManager
