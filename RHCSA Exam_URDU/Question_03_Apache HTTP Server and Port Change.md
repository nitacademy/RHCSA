# EXAM QUESTION #3: Configuring and Securing an Apache HTTP Service

> Remember `Apache HTTP Server` = this is the official name of the software package you install (dnf install httpd)..
On Node1, configure the `Apache HTTP Server` to meet the following requirements:
* The Apache web service must be installed, enabled, and running
* The web server must listen on TCP port 85
* The Service must be accessible from `both the local system and external hosts.`
* When curled or accessed via a web browser, the server must display the following message:
      `Welcome to the Apache Web Server!`

---

## Hal (Solution) — Rocky Linux 9

Qadam 1 se 7 tak **Node1** par kaam karein. Qadam 8 ke liye **Node2** ya koi doosra computer istemal karein.

### 1. Apache install karke chalayen

Node1 ka console kholen aur root user ban jaayen.

```bash
su -
```

```bash
dnf install -y httpd policycoreutils-python-utils firewalld
systemctl enable --now httpd
systemctl status httpd --no-pager
```

Dekhein ke service ka status `enabled` aur `active (running)` hai.

### 2. Apache ka port 85 set karein

```bash
vi /etc/httpd/conf/httpd.conf
```

1. `/^Listen 80$` likhein aur **Enter** dabayen taake asal line mil jaye.
2. Poori line badalne ke liye `cc` dabayen aur neeche wali line likhein. Shuru mein `#` na lagayen.

```apache
Listen 85
```

3. **Esc** dabayen, `:wq` likhein aur **Enter** dabayen.

### 3. SELinux mein Apache ko TCP port 85 istemal karne ki ijazat dein

```bash
getenforce
semanage port -l | grep '^http_port_t'
```

Agar `http_port_t` ki TCP list mein port `85` pehle se maujood hai to Qadam 4 par jaayen. Warna port shamil karein aur list dobara check karein.

```bash
semanage port -a -t http_port_t -p tcp 85
semanage port -l | grep '^http_port_t'
```

### 4. Configuration check karke Apache restart karein

```bash
httpd -t
```

Jab `Syntax OK` nazar aaye to service restart karein.

```bash
systemctl restart httpd
```

### 5. Firewalld mein doosre computers ko access dein

```bash
systemctl enable --now firewalld
ip -br -4 address
firewall-cmd --get-active-zones
```

Node1 ko Node2 se jorne wale interface ka IPv4 address likh lein. Output mein us interface ka firewall zone dekhein. Agar zone ka naam `public` se mukhtalif hai to neeche us ka asal naam likhein.

```bash
firewall-cmd --permanent --zone=public --add-port=85/tcp
firewall-cmd --reload
firewall-cmd --zone=public --query-port=85/tcp
```

Aakhri command ka jawab `yes` hona chahiye. Is mashq ke liye sirf `85/tcp` kholna hai.

### 6. Welcome page banayen

Lab server ke home page par sawal mein diya gaya paigham bilkul isi tarah likhein. Is command se `index.html` ka purana matn badal jaye ga.

```bash
printf '%s\n' 'Welcome to the Apache Web Server!' > /var/www/html/index.html
restorecon -v /var/www/html/index.html
```

---

## Tasdeeq (Verification)

### 7. Node1 par local test karein

```bash
systemctl is-enabled httpd
systemctl is-active httpd
ss -ltnp 'sport = :85'
curl -fsS http://localhost:85/
```

Pehli do commands ka jawab `enabled` aur `active` hona chahiye. Dekhein ke `httpd` tamam interfaces par port `85` par listen kar raha hai. Aakhri command se neeche diya gaya paigham nazar aana chahiye.

```text
Welcome to the Apache Web Server!
```

### 8. Node2 ya kisi doosre computer se test karein

**Node2** par misaal ke IP `172.16.13.50` ki jagah **Node1** ka woh IP likhein jo Qadam 5 mein mila tha. IP ke saath `/24` jaisa subnet prefix na likhein.

```bash
curl -fsS http://172.16.13.50:85/
```

**Node2** ke browser mein bhi yahi URL kholen. Terminal aur browser dono mein bilkul yahi paigham nazar aana chahiye.

```text
Welcome to the Apache Web Server!
```

### Agar test kamyab na ho

- **Apache start na ho** — Node1 par `journalctl -u httpd -n 30 --no-pager` chalayen. Agar port 85 par bind karte waqt `Permission denied` aaye to Qadam 3 dobara check karein.
- **Sirf Node2 par test nakaam ho** — Node1 ka IP address, URL mein `:85` aur Qadam 5 ka firewall zone dobara check karein.
