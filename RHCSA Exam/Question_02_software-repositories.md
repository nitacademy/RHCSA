# RHCSA Mashqi Sawal 2 — DNF repositories configure karein

**Rocky Linux 9 · Node 1**

## Hissa 1 — Sawal

**Node 1** par DNF ko is tarah configure karein ke woh is mashq ke liye diye gaye **BaseOS** aur **AppStream** repositories se packages hasil kar sake.

| Repository | Network ka pata |
|---|---|
| BaseOS | `<BaseOS URL>` |
| AppStream | `<AppStream URL>` |

1. Dono repositories ko enable karein.
2. Settings foran laagu karein aur yaqeen karein ke reboot ke baad bhi dono repositories kaam karein.
3. Tasdeeq karein ke DNF dono repositories ka data parh sakta hai aur in se package install kar sakta hai.

---

## Hissa 2 — Hal (Solution)

### Qadam 1 — Maujooda repositories check karein

```bash
su -
dnf repolist --all
ls -l /etc/yum.repos.d/
```

Pehle se maujood repository files ko rehne dein. **2A** ya **2B** mein se sirf aik tareeqa chunein. Phir usi terminal mein **Qadam 3** par jaayen.

### Qadam 2A — Diye gaye network URLs istemal karein

Har command alag chalayen. Jab terminal URL maange to us repository ka mukammal URL paste karein aur **Enter** dabayen.

```bash
read -r -p 'BaseOS URL: ' BASEOS
```

```bash
read -r -p 'AppStream URL: ' APPSTREAM
```

Agar instructor ne sirf aik URL diya hai aur us ke andar dono directories hain to pehle pate ke aakhir mein `/BaseOS` aur doosre ke aakhir mein `/AppStream` lagayen. Ab **Qadam 3** par jaayen.

### Qadam 2B — Rocky Linux 9 ki DVD se offline setup karein

1. Mukammal **DVD ISO** ko VM ki virtual CD/DVD drive se attach karein. Reboot ke baad bhi ISO attach rehni chahiye. Device ka naam check karein aur mount point banayen.

```bash
lsblk -f
mkdir -p /repo
vi /etc/fstab
```

2. Agar `/repo` ki entry pehle se maujood nahin hai to **G** aur phir **o** dabayen. Neeche wali line sirf aik baar likhein. Agar DVD device ka naam mukhtalif hai to `/dev/sr0` ki jagah woh naam likhein.

```text
/dev/sr0  /repo  iso9660  ro,nofail  0  0
```

3. **Esc** dabayen, `:wq` likhein aur **Enter** dabayen. File check karein aur mount karne se pehle har ghalti durust karein.

```bash
findmnt --verify
```

4. DVD mount karein aur dekhein ke dono metadata files maujood hain.

```bash
systemctl daemon-reload
mount /repo
findmnt /repo
ls /repo/BaseOS/repodata/repomd.xml
ls /repo/AppStream/repodata/repomd.xml
```

5. Local repositories ke pate set karein. Baray aur chhotay huroof bilkul isi tarah likhein.

```bash
BASEOS='file:///repo/BaseOS'
APPSTREAM='file:///repo/AppStream'
```

### Qadam 3 — Repository files banayen

Dono pate check karein aur dekhein ke DNF plugin maujood hai.

```bash
printf '%s\n' "$BASEOS" "$APPSTREAM"
dnf config-manager --help
```

**Agar plugin maujood hai** to yeh commands aik baar chalayen. Dono nayi files ke naam likh lein.

```bash
dnf config-manager --add-repo="$BASEOS"
dnf config-manager --add-repo="$APPSTREAM"
ls -lt /etc/yum.repos.d/
```

Har nayi file ke liye `vi /etc/yum.repos.d/` likhein aur us ke baad file ka naam likhein. File ka naam mukammal karne ke liye **Tab** dabayen. Asal `baseurl` rehne dein. Section ID aur baqi settings ko Qadam 4 ke mutabiq badlein.

**Agar plugin maujood nahin hai** to aik file banayen aur Qadam 4 ke dono sections us mein likhein.

```bash
vi /etc/yum.repos.d/rhcsa-q2.repo
```

### Qadam 4 — Dono repositories ko save aur enable karein

Edit karne ke liye **i** dabayen. Neeche DVD ki misaal di gayi hai. **2A** ke liye dono `baseurl=` lines mein asal network URLs likhein. Har file save karne ke liye **Esc** dabayen, `:wq` likhein aur **Enter** dabayen.

**BaseOS**

```ini
[q2-baseos]
name=Rocky Linux 9 - BaseOS
baseurl=file:///repo/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9
```

**AppStream**

```ini
[q2-appstream]
name=Rocky Linux 9 - AppStream
baseurl=file:///repo/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9
```

Rocky Linux 9 ke signed packages ke liye `gpgcheck=1` rehne dein. Agar lab ki signing key mukhtalif hai to us key ka tasdeeq shuda pata likhein. Transcript mein `gpgcheck=0` se package ke signature ki jaanch band ho jati hai.

---

## Hissa 3 — Tasdeeq (Verification)

### Qadam 5 — Dono repositories check karein

```bash
dnf repolist --enabled
dnf --repo=q2-baseos --refresh makecache
dnf --repo=q2-appstream --refresh makecache
```

List mein `q2-baseos` aur `q2-appstream` dono nazar aane chahiye aur dono cache commands kamyab honi chahiye. Agar metadata file na mile to `baseurl` mein khaas taur par `BaseOS` aur `AppStream` ki spelling check karein. DVD ke liye `findmnt /repo` bhi chalayen.

### Qadam 6 — Package install karke dekhein

Is test mein sirf dono nayi repositories istemal karein. Agar `nmap` pehle se install hai to koi aur aisa package chunein jo repository mein maujood ho magar system par install na ho. Dono commands mein us ka naam likhein.

```bash
dnf --repo=q2-baseos --repo=q2-appstream install nmap
rpm -q nmap
```

Installation ki tafseel dekh kar `y` dabayen. Doosri command ke output mein install huay package ka naam aur version nazar aana chahiye.

### Qadam 7 — Reboot ke baad dobara check karein

Jab aap tayyar hon to practice VM restart karein.

```bash
reboot
```

Dobara login karke neeche di gayi commands chalayen. Agar DVD ka tareeqa istemal kiya tha to root banne ke foran baad `findmnt /repo` bhi chalayen.

```bash
su -
dnf repolist --enabled
dnf --repo=q2-baseos --repo=q2-appstream --refresh makecache
```

Dono repository IDs ab bhi list mein nazar aani chahiye aur DNF ko baghair kisi error ke metadata refresh karna chahiye.
