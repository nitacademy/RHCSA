# RHCSA Exam Question #10 — Files Dhoondein, Copy Karein aur Permissions Barqarar Rakhein

**Rocky Linux 9 · Node1**

## 1. Imtihani Sawal

**Node1** par neeche diye gaye kaam karein.

1. `/etc` aur us ki tamam subdirectories mein aisi regular files dhoondein jin ka size **900 KB se zyada aur 5 MB se kam** ho.
2. Tamam matching files ko `/find/largefiles` mein copy karein.
3. Copy karte waqt har file ka asal owner, group, permissions aur timestamps barqarar rakhein.

---

## 2. Hal (Solution)

### Qadam 1 — Root user ban jaayen

```bash
su -
```

### Qadam 2 — Files copy karne ke liye directory banayen

```bash
mkdir -p /find/largefiles
ls -ld /find/largefiles
```

Agar `/find` pehle se maujood nahin hai to `-p` usay bhi bana deta hai. Is mashq ke liye khaali directory istemal karein.

### Qadam 3 — Copy karne se pehle files ki list dekhein

```bash
find /etc -type f -size +900k -size -5242880c -printf '%s %p\n'
```

Pehle column mein size bytes mein aur doosre mein file ka poora rasta nazar aayega.

| Option | Kya select hota hai |
|---|---|
| `-type f` | Sirf regular files |
| `-size +900k` | 921,600 bytes se zyada |
| `-size -5242880c` | 5,242,880 bytes se kam |

**Size ka khayal rakhein** — Is lab mein GNU `find` ki binary units (900 KiB aur 5 MiB) istemal hui hain. `c` ka matlab bytes hai. `-size -5M` lagane se 4.5 MiB ki file ka size 5 MiB gina jata hai aur woh file reh jati hai. Bytes wali shart 4.5 MiB ki file ko shamil karti hai aur bilkul 5 MiB ki file ko chhor deti hai.

### Qadam 4 — Dekhein ke alag directories mein aik hi naam ki files to nahin

```bash
find /etc -type f -size +900k -size -5242880c -printf '%f\n' | sort | uniq -d
```

Agar koi naam nazar na aaye to **5A** istemal karein. Agar koi naam nazar aaye to **5B** istemal karein taake aik file doosri ki jagah na le. Copy ki sirf aik command chalayen.

### Qadam 5A — Files ko seedha destination directory mein copy karein

```bash
find /etc -type f -size +900k -size -5242880c -exec cp -a -- {} /find/largefiles/ \;
```

Yahan `{}` har matching file ka rasta hai. `-a` owner, group, permissions aur timestamps barqarar rakhta hai. Aakhir mein `\;` se `-exec` ki command mukammal hoti hai.

### Qadam 5B — Sirf jab aik hi naam ki mukhtalif files hon

```bash
find /etc -type f -size +900k -size -5242880c -exec cp -a --parents -- {} /find/largefiles/ \;
```

`--parents` ke saath `/etc/app/config.dat` ki copy `/find/largefiles/etc/app/config.dat` par banti hai. Is tarah aik hi naam ki files alag subdirectories mein rehti hain.

---

## 3. Tasdeeq (Verification)

### Qadam 6 — Files ka size aur tadaad check karein

```bash
ls -lh /find/largefiles
find /find/largefiles -type f -printf '%s %p\n'
```

Pehli command se asal matching files aur doosri se copy ki gayi files ginein. Agar destination shuru mein khaali thi to dono ki tadaad barabar honi chahiye.

```bash
find /etc -type f -size +900k -size -5242880c -printf '.' | wc -c
find /find/largefiles -type f -printf '.' | wc -c
```

### Qadam 7 — Owner, group, permissions aur timestamps ka muqabla karein

Qadam 3 se kisi aik asal file ka rasta aur Qadam 6 se us ki copy ka rasta chunein. Har command alag chalayen aur jab rasta maanga jaye to poora rasta likhein.

```bash
read -r -p 'Source path: ' src
```

```bash
read -r -p 'Copied path: ' dst
```

```bash
stat -c '%n | %U:%G | %a | %s bytes | atime=%x | mtime=%y' -- "$src" "$dst"
```

Owner, group, mode, bytes aur modification time ka muqabla karein. Copy mein asal access time bhi mehfooz rehta hai, lekin baad mein file parhne se woh badal sakta hai. Inode ka change time (`ctime`) copy nahin hota.
