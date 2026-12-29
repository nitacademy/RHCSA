# Exam Question #5 — Shared Group Directories aur Permissions

**Rocky Linux 9 · Node1**

## Imtihani Sawal

**Node1** par do shared directories banayen, `/groups/admins` aur `/groups/users`. Har directory ki permissions neeche di gayi hidayaat ke mutabiq set karein.

### 1. `/groups/admins`

- Directory ka owner `root` aur group `admins` rakhein.
- `root` aur `admins` ke tamam members ko read, write aur execute ki permissions dein.
- Baqi users ko koi access na dein.
- Is directory mein banne wali har nayi file aur subdirectory ka group khud-ba-khud `admins` hona chahiye.

### 2. `/groups/users`

- Directory ka owner `root` aur group `users` rakhein.
- `root` aur `users` ke tamam members ko read, write aur execute ki permissions dein.
- Baqi users ko koi access na dein.
- Is directory mein kisi file ko sirf us file ka owner ya `root` delete kar sake.

---

## Hal (Solution)

### 1. Root user ban kar groups check karein

```bash
su -
```

```bash
getent group admins
getent group users
```

Question 4 ke dono groups nazar aane chahiye. Agar koi group maujood nahin hai to pehle usay banayen.

### 2. Dono directories banayen

```bash
mkdir -p /groups/admins /groups/users
ls -ld /groups /groups/admins /groups/users
```

Agar `/groups` pehle se maujood nahin hai to `-p` usay bhi bana deta hai.

### 3. `/groups/admins` par setgid lagayen

```bash
chown root:admins /groups/admins
chmod 2770 /groups/admins
```

Shuru ka `2` **setgid** bit lagata hai. Nayi files aur subdirectories ka group khud-ba-khud `admins` ho jata hai. File banane wala user hi us ka owner rehta hai.

`chmod 2770` ka wohi asar hai jo pehle `chmod 770 /groups/admins` aur phir `chmod g+s /groups/admins` chalane se hota hai.

### 4. `/groups/users` par sticky bit lagayen

```bash
chown root:users /groups/users
chmod 1770 /groups/users
```

Shuru ka `1` **sticky bit** lagata hai. Kyun ke is directory ka owner `root` hai, is liye yahan kisi file ko sirf us ka owner ya `root` delete kar sakta hai.

Dono commands mein `770` se owner aur group ko poora access milta hai aur baqi users ko koi access nahin milta.

---

## Tasdeeq (Verification)

### 5. Ownership aur permissions check karein

```bash
stat -c '%A %a %U %G %n' /groups/admins /groups/users
```

**Matlooba natija**

```text
drwxrws--- 2770 root admins /groups/admins
drwxrwx--T 1770 root users /groups/users
```

`admins` ki group permissions mein chhota `s` dekhein. `users` ke liye bara `T` durust hai, kyun ke sticky bit lagi hai aur baqi users ko execute ki permission nahin hai.

### 6. Natasha ke account se group inheritance check karein

Baqi tests ke liye root ke isi terminal mein rahein. Question 4 ke accounts istemal karein.

```bash
id natasha
id harry
id sarah
```

Dekhein ke `natasha` aur `harry` dono groups mein hain aur `sarah` in dono mein se kisi group mein bhi shamil nahin hai. Ab `natasha` ke naam se aik test file aur aik subdirectory banayen.

```bash
admin_file=$(runuser -u natasha -- mktemp /groups/admins/file.XXXXXX)
admin_dir=$(runuser -u natasha -- mktemp -d /groups/admins/dir.XXXXXX)
stat -c '%U %G' "$admin_file" "$admin_dir"
```

**Matlooba natija**

```text
natasha admins
natasha admins
```

### 7. Do group members ke zariye sticky bit check karein

Pehle `harry` ke naam se aik aarzi file banayen. Phir usi directory mein `natasha` ke naam se doosri file banayen. Ab `natasha` ke account se Harry ki file delete karne ki koshish karein.

```bash
harry_file=$(runuser -u harry -- mktemp /groups/users/harry.XXXXXX)
natasha_file=$(runuser -u natasha -- mktemp /groups/users/natasha.XXXXXX)
runuser -u natasha -- rm -f -- "$harry_file"
```

**Operation not permitted** ka paigham aana chahiye. Dekhein ke Harry ki file ab bhi maujood hai. Phir har user ke account se usi ki apni file delete karein.

```bash
ls -l "$harry_file"
runuser -u harry -- rm -- "$harry_file"
runuser -u natasha -- rm -- "$natasha_file"
```

Dono users apni apni file baghair kisi error ke delete kar saken.

### 8. Sarah ka access check karein aur test file aur directory hata dein

```bash
runuser -u sarah -- ls /groups/admins
runuser -u sarah -- ls /groups/users
```

Dono commands par **Permission denied** ka paigham aana chahiye. Ab sirf Qadam 6 mein banayi gayi aarzi file aur directory hata dein.

```bash
rm -- "$admin_file"
rmdir -- "$admin_dir"
```