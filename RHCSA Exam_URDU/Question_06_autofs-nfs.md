# Exam Question #6 - Configuring NFS+Autofs
- NFS provides the storage access. AutoFS automates the mounting and unmounting of that storage.
---
## The Exam Question:
On Node1, configure autofs to automatically mount remote user home directories with teh following requirements:
1. Install and enable the autofs service.
2. Configure automounting so that user home directories are accessed under /homes/remote
3. The remote NFS export is available from server.example.com at /exports/home. This directory continas users john and many home directories as /exports/home/john & /exports/home/mary.
4. Home directories must be mounted on demand and unmounted automatically at 60seconds of inactivity
5. the `autofs` configuration must persist acrsoos reboots.
7. Do not manually mount the filesystem.

BONUS: Configuring Node2 as an NFS Server so that Node1 is its NFS Client

---

## Hal — Node1 ko NFS client banayen · Rocky Linux 9

**Kahan se shuru karein** — Agar NFS server tayyar hai to yahan se shuru karein. Agar aap do VMs par lab bana rahe hain to pehle aakhir mein diya gaya **Node2 ka bonus** mukammal karein. Dono machines par Question 2 ki tarah DNF repositories kaam karni chahiye.

| NFS server ki directory | Node1 par access ka rasta |
|---|---|
| `/exports/home/john` | `/homes/remote/john` |
| `/exports/home/mary` | `/homes/remote/mary` |

### 1. Client ke tools install karein

**Node1** par root user ban kar dono packages install karein.

```bash
su -
```

```bash
dnf install -y autofs nfs-utils
```

### 2. NFS server check karein

Exam mein `server.example.com` istemal karein. Bonus lab mein is qadam aur Qadam 4 mein hostname ki jagah **Node2 ka asal IP address** likhein.

```bash
showmount -e server.example.com
```

List mein `/exports/home` dekhein. Agar server sirf NFSv4 chalata hai to mumkin hai `showmount` kaam na kare. Is surat mein diye gaye export ko Qadam 6 aur 7 mein access karke check karein.

### 3. Mount ka rasta aur 60 second ka idle timeout set karein

```bash
vi /etc/auto.master
```

Neeche wali line sirf aik baar likhein. Agar `/homes/remote` ki entry pehle se maujood hai to usi ko badlein. Baqi lines ko rehne dein.

```text
/homes/remote  /etc/auto.remote  --timeout=60
```

`vi` mein edit karne ke liye **i** dabayen. Save karke bahar aane ke liye **Esc** dabayen, `:wq` likhein aur **Enter** dabayen.

### 4. Indirect map banayen

```bash
vi /etc/auto.remote
```

File mein yeh aik line likh kar save karein. Node1 par aap jis directory ka naam likhte hain, `*` us naam se match karta hai. `&` server ke raste mein wohi naam laga deta hai.

```text
*  -fstype=nfs,rw  server.example.com:/exports/home/&
```

Misaal ke taur par, `/homes/remote/john` kholne par server se `/exports/home/john` milta hai. Aakhri `&` zaroor likhein. Alag alag mount points na banayen, manual mount na karein aur NFS ke yeh raste `/etc/fstab` mein na likhein.

### 5. Boot par autofs enable karein aur maps load karein

```bash
systemctl enable autofs
systemctl restart autofs
systemctl is-enabled autofs
systemctl is-active autofs
```

Aakhri do commands ka jawab `enabled` aur `active` hona chahiye. Maps files mein save hain aur service boot par chalegi, is liye reboot ke baad bhi settings barqarar rahengi.

---

## Tasdeeq — Node1

### 6. John ki directory access karke mount karwayen

Pehli baar access karne se pehle parent directory khaali nazar aa sakti hai. Seedha John ki directory kholen aur phir NFS mounts check karein.

```bash
ls -la /homes/remote/john
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/'
```

Nayi lab mein abhi sirf John ka NFS mount nazar aana chahiye.

### 7. Mary ki directory access karein aur files check karein

```bash
ls -la /homes/remote/mary
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/'
```

Ab Mary ka rasta bhi nazar aana chahiye. Agar aap ne **Node2 ka bonus** setup kiya hai to dono test files parhein.

```bash
cat /homes/remote/john/file1.txt
cat /homes/remote/mary/file2.txt
```

```text
John's home directory from Node2
Mary's home directory from Node2
```

### 8. Khud-ba-khud unmount hona check karein

Tamam terminals mein khuli files band karein aur dono home directories se bahar aa jaayen. Ab 60 second tak kisi bhi directory ko access na karein.

```bash
cd /
sleep 60
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/'
```

**Matlooba natija** — Jab autofs idle mounts check kar le to dono NFS mounts list se hat jaane chahiye. Agar koi rasta ab bhi nazar aaye to thori dair baad sirf `findmnt` wali command dobara chalayen. User ki directory par `ls` chalane se woh phir mount ho jayegi.

### 9. Lab ki VM reboot karne ke baad tasdeeq karein

Jab aap Node1 ko reboot karne ke liye tayyar hon to NFS server chalta rehne dein.

```bash
reboot
```

Dobara login karein aur dekhein ke user ki directory access karne par naya mount ban jata hai.

```bash
systemctl is-active autofs
ls -la /homes/remote/mary
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/mary '
```

---

## Bonus — Node2 ko NFS server banayen

### B1. Dono machines ke IP addresses maloom karein

Yeh command **dono nodes** par chalayen. Jis network par dono VMs aapas mein judi hain, us ke IPv4 addresses likh lein. Aakhir mein `/24` jaisa prefix na likhein.

```bash
ip -br -4 address
```

- **Node1 ka IP** Node2 ki `/etc/exports` file mein likhein.
- **Node2 ka IP** Node1 par `server.example.com` ki jagah likhein.

### B2. Node2 par NFS tools install karein

Bonus ki baqi commands **Node2** par chalayen.

```bash
su -
```

```bash
dnf repolist
dnf install -y nfs-utils firewalld
```

### B3. Lab ki directories aur test files banayen

Is mashq ke liye nayi directories banayen. In files se mount aur read access check hoga. John aur Mary ke login accounts alag se nahin banenge.

```bash
(
umask 022
mkdir -p /exports/home/john /exports/home/mary
printf '%s\n' "John's home directory from Node2" > /exports/home/john/file1.txt
printf '%s\n' "Mary's home directory from Node2" > /exports/home/mary/file2.txt
)
```

### B4. Parent directory ko Node1 ke liye export karein

```bash
vi /etc/exports
```

Yeh line likhein aur misaal ke IP `172.16.13.50` ki jagah **Node1 ka IP** lagayen. IP address aur pehli bracket ke darmiyan space na dein.

```text
/exports/home  172.16.13.50(rw,sync,root_squash)
```

File save karein. Server enable karein, export laagu karein aur dekhein ke output mein Node1 ke liye `/exports/home` nazar aa raha hai.

```bash
systemctl enable --now nfs-server
exportfs -rav
exportfs -v
showmount -e localhost
```

### B5. Lab ke firewall mein NFS aur export ki list dekhne ki ijazat dein

```bash
systemctl enable --now firewalld
firewall-cmd --get-active-zones
```

Agar Node2 ke lab interface ka zone `public` se mukhtalif hai to us ka asal naam likhein. Is lab mein doosri machine se `showmount` chalane ke liye `rpc-bind` aur `mountd` istemal hote hain.

```bash
for service in nfs mountd rpc-bind
do
    firewall-cmd --permanent --zone=public --add-service="$service"
done
firewall-cmd --reload
firewall-cmd --zone=public --list-services
```

Tasdeeq karein ke teeno services list mein hain. Ab **Node1 par Qadam 1** se shuru karein aur Qadam 2 aur 4 mein Node2 ka IP istemal karein.
