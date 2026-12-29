# Exam Question #7 — User ka Cron Job Schedule Karna

**Rocky Linux 9 · Node1**

## Imtihani Sawal

**Node1** par `bruce` ke account se neeche diye gaye kaam karein.

1. Aik cron job banayen jo rozana **raat 12:45 baje** chale.
2. `echo` se bilkul yeh paigham print karein — `EX 200 practice test`.
3. Yaqeen karein ke reboot ke baad bhi job save rahe aur apne muqarrar waqt par chale.
4. Bruce ki apni crontab istemal karein. `/etc/cron.d/` mein koi script ya file na banayen.

---

## Hal (Solution)

### 1. Node1 par cron service check karein

Service check karne ke liye root user ban jaayen. Tasdeeq karein ke Question 4 mein banaya gaya `bruce` ka account maujood hai.

```bash
su -
```

```bash
id bruce
rpm -q cronie
```

Agar `cronie` install nahin hai to yeh command chalayen.

```bash
dnf install -y cronie
```

`crond` ko abhi start karein, boot par enable karein aur system ka local waqt check karein.

```bash
systemctl enable --now crond
timedatectl
```

### 2. Bruce ke account mein jaayen

```bash
su - bruce
```

```bash
whoami
type -P echo
crontab -l
```

Pehli do commands ka jawab `bruce` aur `/usr/bin/echo` hona chahiye. Agar yeh Bruce ki pehli job hai to `no crontab for bruce` ka paigham aana theek hai.

### 3. Bruce ki apni crontab edit karein

```bash
EDITOR=vi crontab -e
```

**i** dabayen aur neeche wali line sirf aik baar editor mein likhein. Pehle se maujood jobs ko rehne dein. Yeh line shell prompt par na chalayen.

```cron
45 0 * * * /usr/bin/echo "EX 200 practice test"
```

**Esc** dabayen, `:wq` likhein aur **Enter** dabayen.

| Minute | Ghanta | Mahine ki tareekh | Mahina | Haftay ka din |
|---|---|---|---|---|
| `45` | `0` | `*` | `*` | `*` |

**Yaad rakhein** — Node1 ke local waqt ke mutabiq `45 0` ka matlab raat 12:45 baje hai. `45 12` ka matlab dopahar 12:45 baje hai. Teen sitaron ki wajah se job rozana chalegi. Is line mein username na likhein kyun ke yeh crontab pehle hi `bruce` ki hai.

---

## Tasdeeq (Verification)

### 4. Save ki gayi entry aur paigham check karein

`bruce` ke account mein rehte huay schedule dekhein aur paigham check karne ke liye echo command alag se chalayen.

```bash
crontab -l
/usr/bin/echo "EX 200 practice test"
```

Save ki gayi job `45 0 * * *` se shuru honi chahiye. Doosri command se yeh paigham nazar aana chahiye.

```text
EX 200 practice test
```

### 5. Root se service aur schedule ki tasdeeq karein

Bruce ki shell se bahar aa kar root par wapas jaayen.

```bash
exit
```

```bash
systemctl is-enabled crond
systemctl is-active crond
crontab -u bruce -l
```

Pehle `enabled`, phir `active` aur us ke baad save ki gayi entry nazar aani chahiye. Lab ki VM reboot hone ke baad root se dobara login karke yehi teen commands chalayen.

### 6. Check karein ke cron ne job chalayi hai ya nahin

Agli baar raat 12:45 bajne ke baad root se yeh command chalayen.

```bash
journalctl -u crond --since today --no-pager | grep -F '(bruce) CMD' | grep -F 'EX 200 practice test'
```

`00:45` par Bruce ki command ki entry dekhein. Log se pata chalta hai ke cron ne command chalayi. Schedule par chalne wala paigham aap ke khule terminal mein nazar nahin aata. Agar journal mein entry na mile aur `/var/log/cron` file maujood ho to usay check karein.

```bash
grep -F '(bruce) CMD' /var/log/cron | grep -F 'EX 200 practice test'
```

---

## Ikhtiyari lab test — Aik minute mein job check karein

1. Root se `crontab -u bruce -e` chalayen. Sirf is job ke waqt wale paanch fields ko aarzi taur par `* * * * *` se badlein. Save karke bahar aa jaayen.
2. Agla minute shuru hone ka intezar karein. Qadam 6 mein di gayi command se log mein naya waqt dekhein.
3. **Rozana ka asal schedule foran wapas lagayen**, chahe log mein entry na bhi mile. Dobara `crontab -u bruce -e` chalayen aur asal line save karein.

```cron
45 0 * * * /usr/bin/echo "EX 200 practice test"
```

Aakhir mein `crontab -u bruce -l` chalayen. Tasdeeq karein ke yeh job sirf aik baar `45 0 * * *` par darj hai aur har minute chalne wali test entry baqi nahin rahi.
