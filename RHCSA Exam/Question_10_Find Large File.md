# RHCSA Exam Question #10 — Locate, Copy and Secure Files

**Rocky Linux 9 · Node1**

## 1. Exam Question

On **Node1**, perform the following tasks.

1. Locate all regular files under `/etc`, including its subdirectories, that are **larger than 900 KB and smaller than 5 MB**.
2. Copy all matching files to `/find/largefiles`.
3. Preserve each file’s original owner, group, permissions and timestamps during the copy.

---

## 2. Solution

### Step 1 — Switch to root

```bash
su -
```

### Step 2 — Create the destination directory

```bash
mkdir -p /find/largefiles
ls -ld /find/largefiles
```

The `-p` option creates `/find` if needed. Use an empty destination for this exercise.

### Step 3 — Preview the matching files

```bash
find /etc -type f -size +900k -size -5242880c -printf '%s %p\n'
```

The first column shows the exact size in bytes. The second shows the full path.

| Option | What it selects |
|---|---|
| `-type f` | Regular files only |
| `-size +900k` | More than 921,600 bytes |
| `-size -5242880c` | Fewer than 5,242,880 bytes |

**Size check** — This lab uses the binary units of GNU `find` (900 KiB and 5 MiB). The `c` suffix counts bytes. Using `-size -5M` rounds a 4.5 MiB file up to 5 MiB and skips it. The byte limit includes that file and excludes a file exactly 5 MiB in size.

### Step 4 — Check for duplicate filenames

```bash
find /etc -type f -size +900k -size -5242880c -printf '%f\n' | sort | uniq -d
```

If the command prints nothing, use **5A**. If it prints any filenames, use **5B** so one file cannot overwrite another. Run only one copy command.

### Step 5A — Copy files directly into the destination

```bash
find /etc -type f -size +900k -size -5242880c -exec cp -a -- {} /find/largefiles/ \;
```

Here `{}` represents each matching path. The `-a` option preserves ownership, permissions and timestamps. The final `\;` ends the command passed to `-exec`.

### Step 5B — Only for duplicate filenames

```bash
find /etc -type f -size +900k -size -5242880c -exec cp -a --parents -- {} /find/largefiles/ \;
```

With `--parents`, a file such as `/etc/app/config.dat` is copied to `/find/largefiles/etc/app/config.dat`. This keeps files with the same name in separate subdirectories.

---

## 3. Verification

### Step 6 — Check file sizes and counts

```bash
ls -lh /find/largefiles
find /find/largefiles -type f -printf '%s %p\n'
```

Compare the number of source matches with the number of copied files. Both counts should match if the destination started empty.

```bash
find /etc -type f -size +900k -size -5242880c -printf '.' | wc -c
find /find/largefiles -type f -printf '.' | wc -c
```

### Step 7 — Compare ownership, permissions and timestamps

Choose one source path from Step 3 and its copy from Step 6. Run each command separately, entering the full path at each prompt.

```bash
read -r -p 'Source path: ' src
```

```bash
read -r -p 'Copied path: ' dst
```

```bash
stat -c '%n | %U:%G | %a | %s bytes | atime=%x | mtime=%y' -- "$src" "$dst"
```

Compare the owner, group, mode, byte count and modification time. The copy preserves the original access time, but reading either file later can change it. The inode change time (`ctime`) is not preserved.
