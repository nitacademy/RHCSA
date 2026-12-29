# EXAM QUESTION #8: Ownership, Permissions, and ACL's
* ACL's are no longer part of RHCSA 10 exam anymore.

## 1. Exam Question #8

On Node1, copy the file /etc/fstab to /var/tmp and configure its ownership and permissions to meet the followign requirements:
`(If the questions says "Copy the file and ensure its original persmissions and timestamps are preserved, "then  -p flag is mandatory, like cp -p or if the word recursive is used then cp -r)`
* The copied file must be onwed by root. 
* The file must belong to the admins group.
* The file must not be executable by any user.
* The user owner and group owner should have read and write access.
* User harry must have read and write access to the file.
* User bruce can read but not write to the file.
* User natasha must have no read or write access to the file.
* All other users, including users created in the future, must have read-only access to the file.

---

## 2. Hal (Solution) — Rocky Linux 9

### Qadam 1 — Accounts aur ACL tools check karein

**Node1** par root user ban jaayen. Question 4 mein banaya gaya group aur accounts check karein.

```bash
su -
```

```bash
getent group admins
id harry
id bruce
id natasha
rpm -q acl
```

Agar `acl` package install nahin hai to yeh command chalayen.

```bash
dnf install -y acl
```

### Qadam 2 — File copy karein

Lab ke liye nayi copy banayen. Agar `/var/tmp/fstab` pehle se maujood hai to usay badalne se pehle check karein. Tamam tabdeeliyan sirf copy par karein.

```bash
cp -i /etc/fstab /var/tmp/fstab
ls -l /var/tmp/fstab
```

### Qadam 3 — Owner, group aur bunyadi permissions set karein

```bash
chown root:admins /var/tmp/fstab
chmod 664 /var/tmp/fstab
```

**Yahan `664` istemal karein.** Pehla `6` user `root` ko aur doosra `6` group `admins` ko read aur write ki ijazat deta hai. Aakhri `4` baqi users ko sirf read ki ijazat deta hai. Kisi ko execute ki ijazat nahin milti.

### Qadam 4 — Teen users ki ACL permissions set karein

```bash
setfacl -m u:harry:rw- /var/tmp/fstab
setfacl -m u:bruce:r-- /var/tmp/fstab
setfacl -m u:natasha:--- /var/tmp/fstab
```

Agar kisi user ke naam ki ACL entry maujood ho to usay group ki permissions par tarjeeh milti hai. Bruce aur Natasha dono `admins` ke members hain, phir bhi Bruce sirf file parh sakta hai aur Natasha ko koi access nahin milta.

---

## 3. Tasdeeq (Verification)

### Qadam 5 — Ownership aur tamam ACL entries check karein

```bash
ls -l /var/tmp/fstab
getfacl -p /var/tmp/fstab
```

Listing mein `-rw-rw-r--+` dekhein. Is file par `+` extended ACL ki nishani hai. Neeche di gayi entries ko naam se milayen. User IDs ke mutabiq in ki tarteeb badal sakti hai.

```text
# file: /var/tmp/fstab
# owner: root
# group: admins
user::rw-
user:harry:rw-
user:natasha:---
user:bruce:r--
group::rw-
mask::rw-
other::r--
```

`group::rw-` aur `mask::rw-` dono check karein. Mask naam se darj users aur groups ki permissions ki had muqarrar karta hai. Sirf `mask::rw-` dekh kar yeh tasdeeq nahin hoti ke `admins` ko write ki ijazat hai.

### Qadam 6 — File badle baghair access check karein

Yeh commands root se chalayen. Question 4 ki user `sarah` ko `admins` se bahar ke user ki misaal ke taur par istemal karein. In checks se file mein kuch likha nahin jata aur file execute bhi nahin hoti.

```bash
for user in harry bruce natasha sarah
do
    printf '%s ' "$user"
    for perm in r w x
    do
        if runuser -u "$user" -- /usr/bin/test "-$perm" /var/tmp/fstab
        then
            printf '%s' "$perm"
        else
            printf '%s' '-'
        fi
    done
    printf '\n'
done
```

**Matlooba natija**

```text
harry rw-
bruce r--
natasha ---
sarah r--
```

Aindah banne wala user agar `admins` ka member na ho aur us ke naam ki ACL entry bhi na ho to usay khud-ba-khud `other::r--` milta hai. `admins` ke naye member ko group ki permissions milti hain, jab tak us ke naam ki alag ACL entry na ho.
