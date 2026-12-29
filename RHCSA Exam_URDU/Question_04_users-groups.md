# Exam Question #4 - USER and GROUP Management

## The Exam Question:
On Note1, perform the following user and group management tasks:
1. Create a group named `admins` with a fixed GID of 3500
2. Create a group named `users`
3. Create the following user accounts with the specified requirements:
```bash
harry
    - Primary group `admins`
    - Secondary group `users`
    - User ID 3455
natasha
    - Supplementary groups: `admins` and `users`
    - User ID of 3456
sarah
    - Must not be a member of the `admins` group
    - Must not hav access to an interactive shell
bruce
    - Member of `admins` group
    - Home direcctory must be created explicitly
```
4. Set the password for all created users to: `password`

---

## Hal (Solution) — Rocky Linux 9

### 1. Node1 par root user ban jaayen

```bash
su -
```

### 2. Groups banayen

`admins` group ki GID `3500` rakhein. Agar `users` group pehle se maujood hai to usi ko istemal karein.

```bash
groupadd -g 3500 admins
getent group users || groupadd users
```

### 3. harry ka account banayen

UID `3455` rakhein. `admins` ko primary group aur `users` ko supplementary group banayen.

```bash
useradd -u 3455 -g admins -G users harry
```

### 4. natasha ka account banayen

UID `3456` rakhein aur dono supplementary groups mein shamil karein. Group names ke darmiyan comma lagayen aur space na dein.

```bash
useradd -u 3456 -G admins,users natasha
```

### 5. sarah ka account baghair interactive shell ke banayen

Shell ko `nologin` par set karein aur `sarah` ko `admins` group mein shamil na karein.

```bash
useradd -s /sbin/nologin sarah
```

### 6. bruce ka account aur home directory banayen

Home directory banane ke liye chhota `-m` istemal karein. `bruce` ko `admins` group mein shamil karne ke liye bara `-G` istemal karein.

```bash
useradd -m -G admins bruce
```

### 7. Chaaron accounts ka password set karein

Jab chaaron accounts kamyabi se ban jaayen to practice VM par yeh loop chalayen. Sab ke liye aik hi password sirf is lab mein istemal karein.

```bash
for user in harry natasha sarah bruce
do
    printf '%s\n' 'password' | passwd --stdin "$user"
done
```

Dekhein ke chaaron users ke passwords kamyabi se set ho gaye hain.

---

## Tasdeeq (Verification)

### 8. Groups aur user IDs check karein

```bash
getent group admins
getent group users
id harry
id natasha
id sarah
id bruce
```

| Account | Kya nazar aana chahiye |
|---|---|
| `harry` | UID `3455`, primary group `3500(admins)`, supplementary group `users` |
| `natasha` | UID `3456`, supplementary groups `admins` aur `users` |
| `sarah` | Groups ki list mein `admins` nahin hona chahiye |
| `bruce` | Groups ki list mein `admins` hona chahiye |

Primary group ki tasdeeq ke liye `id harry` chalayen. `getent group admins` ki list mein `harry` ka naam zaroori nahin ke nazar aaye, kyun ke `admins` us ka primary group hai.

### 9. Sarah ki shell aur Bruce ki home directory check karein

```bash
getent passwd sarah
ls -ld /home/bruce
```

- `sarah` ki entry ke aakhir mein `/sbin/nologin` hona chahiye.
- `/home/bruce` directory maujood honi chahiye aur us ka owner `bruce` hona chahiye.

### 10. Aam user ke account se login check karein

Root se `harry` ke account mein jaayen.

```bash
su - harry
```

Ab `harry` ke account se `sarah` mein login karne ki koshish karein. Jab password maanga jaye to `password` likhein. Interactive shell nahin khulni chahiye.

```bash
su - sarah
```

Ab `harry` ke usi prompt se `bruce` mein login karein. `password` likhein aur phir `whoami` chalayen.

```bash
su - bruce
```

```bash
whoami
```

Agar jawab `bruce` hai to pehli baar `exit` se `harry` aur doosri baar `exit` se root par wapas aa jaayen.

```bash
exit
exit
```
