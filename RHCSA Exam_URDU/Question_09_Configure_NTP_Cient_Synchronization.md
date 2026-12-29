# RHCSA — NTP Client Synchronization · Rocky Linux 9

## 1. Exam Question #09
On **Node1**, configure the system to synchronize its system time with the NTP server time.google.com and meet the gollowing requirements
   * Configure Node1 to use `time.google.com` as its only time source.
   * Ensure time synchronization is enable and active.
   * The configuration must persist across reboots.
   * Verify that the system clock is synchronized with the configured NTP server

---

## 2. Hal (Solution) — Rocky Linux 9

### Qadam 1 — Check karein ke Chrony install hai ya nahin

**Node1** par root user ban jaayen.

```bash
su -
```

```bash
rpm -q chrony
```

Agar package install nahin hai to yeh command chalayen.

```bash
dnf install -y chrony
```

### Qadam 2 — Maujooda settings check karein

```bash
systemctl status chronyd --no-pager
timedatectl
getent hosts time.google.com
```

Dekhein ke `time.google.com` ka IP address mil raha hai. Agar `chronyd` chal raha hai to maujooda time sources ki list dekhein.

```bash
chronyc -N sources
```

### Qadam 3 — Sirf time.google.com ko waqt ka source banayen

```bash
vi /etc/chrony.conf
```

1. **i** dabayen. Har active `pool`, `peer`, `refclock` aur doosre `server` ki line ke shuru mein `#` lagayen.
2. Agar `sourcedir /run/chrony-dhcp` ki line maujood hai to us ke shuru mein bhi `#` lagayen. Is se DHCP doosre NTP servers shamil nahin karega. Agar mazeed source files hain to un mein bhi doosre servers check karein.
3. Google ke liye neeche wali line sirf aik baar active rakhein. Baqi ghair mutaliqa settings ko na badlein.

```text
server time.google.com iburst
```

4. **Esc** dabayen, `:wq` likhein aur **Enter** dabayen.

### Qadam 4 — Configuration check karein aur service chalayen

```bash
chronyd -p | grep -E '^(server|pool|peer|refclock|sourcedir)[[:space:]]'
```

Sirf `server time.google.com iburst` time server ke taur par nazar aana chahiye. Agar koi aur source nazar aaye to restart se pehle usay durust karein. Ab boot par service enable karein aur save ki gayi configuration laagu karein.

```bash
systemctl enable chronyd
systemctl restart chronyd
```

---

## 3. Tasdeeq (Verification)

### Qadam 5 — Service aur muntakhib server check karein

```bash
systemctl is-enabled chronyd
systemctl is-active chronyd
chronyc -N sources
```

Pehli do commands ka jawab `enabled` aur `active` hona chahiye. List mein **sirf aik source** hona chahiye aur us ki line is tarah shuru honi chahiye.

```text
^* time.google.com
```

`*` ka nishan batata hai ke Chrony ne is source ko chuna hai. `-N` se wohi hostname nazar aata hai jo aap ne configure kiya tha. Agar restart ke foran baad `^?` aaye to thori dair baad dobara check karein.

### Qadam 6 — System clock ki tasdeeq karein

```bash
timedatectl
chronyc tracking
```

`timedatectl` ke output mein yeh dono lines dekhein.

```text
System clock synchronized: yes
              NTP service: active
```

`chronyc tracking` mein dekhein ke `Leap status` ki value `Normal` hai. Sirf service active hone se yeh sabit nahin hota ke system clock synchronize ho chuki hai.

### Qadam 7 — Lab ki VM reboot karne ke baad settings check karein

Jab aap tayyar hon to Node1 restart karein.

```bash
reboot
```

Dobara login karke Qadam 5 aur 6 dohrayen. Network chalu hone aur Chrony ko dobara `time.google.com` chunne ke liye thora waqt dein.

---

## 4. Agar system clock synchronize na ho

```bash
ip -br -4 address
ip route
getent hosts time.google.com
journalctl -u chronyd -b -n 20 --no-pager
```

- **Ghalat gateway** — `default via` ke baad likhe IP ko lab ke router ke asal IP se milayen. Agar IP ghalat hai to VM console se `nmtui` kholen, active connection ka IPv4 gateway durust karein aur connection dobara activate karein. Gateway ke aakhir mein `.1` ya `.2` hona zaroori nahin.
- **IP address na mile** — Node1 ki DNS settings check karein.
- **Source par `^?` hi rahe** — Check karein ke network UDP port `123` par NTP requests bhejne aur un ke jawab wapas aane deta hai. Sirf ping kamyab hone se NTP ki tasdeeq nahin hoti.

Agar `timedatectl` mein NTP service inactive ho to `timedatectl set-ntp true` chalayen aur `systemctl status chronyd` se status check karein.

Masla durust karne ke baad `chronyd` restart karein aur Qadam 5 aur 6 dohrayen.

```bash
systemctl restart chronyd
```
