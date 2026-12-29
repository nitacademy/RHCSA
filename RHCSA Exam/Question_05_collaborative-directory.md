# Exam Question #5 — Shared Group Directories and Permissions

**Rocky Linux 9 · Node1**

## The Exam Question

On **Node1**, create two shared directories, `/groups/admins` and `/groups/users`. Configure access to each directory as follows.

### 1. `/groups/admins`

- Set the owner to `root` and the group to `admins`.
- Give `root` and members of `admins` read, write and execute permissions.
- Give all other users no access.
- Make every new file and subdirectory inherit the `admins` group automatically.

### 2. `/groups/users`

- Set the owner to `root` and the group to `users`.
- Give `root` and members of `users` read, write and execute permissions.
- Give all other users no access.
- Allow only the file owner or `root` to delete a file from this directory.

---

## Solution

### 1. Switch to root and check the groups

```bash
su -
```

```bash
getent group admins
getent group users
```

Both groups from Question 4 should appear. If either is missing, create it before continuing.

### 2. Create both directories

```bash
mkdir -p /groups/admins /groups/users
ls -ld /groups /groups/admins /groups/users
```

The `-p` option creates the parent directory `/groups` if needed.

### 3. Configure group inheritance on `/groups/admins`

```bash
chown root:admins /groups/admins
chmod 2770 /groups/admins
```

The leading `2` sets the **setgid** bit. New files and subdirectories inherit the group `admins`. The user who creates a file remains its owner.

The two commands `chmod 770 /groups/admins` and `chmod g+s /groups/admins` together give the same result as `chmod 2770 /groups/admins`.

### 4. Restrict file deletion in `/groups/users`

```bash
chown root:users /groups/users
chmod 1770 /groups/users
```

The leading `1` sets the **sticky bit**. Since `root` owns this directory, only the file owner or `root` can delete a file here.

In both modes, `770` gives the owner and group full access and gives others no access.

---

## Verification

### 5. Check ownership and permissions

```bash
stat -c '%A %a %U %G %n' /groups/admins /groups/users
```

**Expected output**

```text
drwxrws--- 2770 root admins /groups/admins
drwxrwx--T 1770 root users /groups/users
```

Look for lowercase `s` in the group permissions for `admins`. Uppercase `T` is correct for `users` because the sticky bit is set and others have no execute permission.

### 6. Test group inheritance as Natasha

Stay in the same root terminal for the remaining tests. Use the accounts from Question 4.

```bash
id natasha
id harry
id sarah
```

Confirm that `natasha` and `harry` belong to both groups and that `sarah` belongs to neither. Create a test file and a subdirectory as `natasha`.

```bash
admin_file=$(runuser -u natasha -- mktemp /groups/admins/file.XXXXXX)
admin_dir=$(runuser -u natasha -- mktemp -d /groups/admins/dir.XXXXXX)
stat -c '%U %G' "$admin_file" "$admin_dir"
```

**Expected output**

```text
natasha admins
natasha admins
```

### 7. Test the sticky bit with two group members

Create a temporary file as `harry`. Confirm that `natasha` can create her own file in the same directory, then try to delete Harry’s file as `natasha`.

```bash
harry_file=$(runuser -u harry -- mktemp /groups/users/harry.XXXXXX)
natasha_file=$(runuser -u natasha -- mktemp /groups/users/natasha.XXXXXX)
runuser -u natasha -- rm -f -- "$harry_file"
```

Expect **Operation not permitted**. Confirm Harry’s file still exists, then let each owner delete their own file.

```bash
ls -l "$harry_file"
runuser -u harry -- rm -- "$harry_file"
runuser -u natasha -- rm -- "$natasha_file"
```

Both owners should succeed without errors.

### 8. Check access as Sarah and remove the test items

```bash
runuser -u sarah -- ls /groups/admins
runuser -u sarah -- ls /groups/users
```

Both commands should report **Permission denied**. Remove only the temporary items from Step 6.

```bash
rm -- "$admin_file"
rmdir -- "$admin_dir"
```
