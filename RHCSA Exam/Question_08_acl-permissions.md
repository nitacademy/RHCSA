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


## Exam Question #8 Solution
## Solution Question 1
```bash
cp -p /etc/fstab /var/tmp/fstab
ls -ld /var/tmp/fstab
-rw-r--r--. 1 root root 666 Oct 12 10:21 /var/tmp/fstab
```

## Solution Question 2 and 3 - copied file must be owned by root and belong to 'admins' group
```bash
ls -ld /var/tmp/fstab
-rw-r--r--. 1 root root 666 Oct 12 10:21 /var/tmp/fstab
chown root:admins /var/tmp/fstab
#Check
ls -ld /var/tmp/fstab
-rw-r--r--. 1 root admins 666 Oct 12 10:21 /var/tmp/fstab
```
## Solution Question 4 - file must not be executable by any user
```bash
ls -ld /var/tmp/fstab
-rw-r--r--. 1 root admins 666 Oct 12 10:21 /var/tmp/fstab
chmod -x /var/tmp/fstab     #ugo-x, a-x   -x means we are removing executable permissions
-rw-r--r--. 1 root admins 666 Oct 12 10:21 /var/tmp/fstab
```

## Solution Question 5 and 9
```bash
chmod 664 /var/tmp/fstab
ls -ld /var/tmp/fstab
```
## Solution 6,7,8 - Assign special permissions to harry, bruce and natasha
```bash
setfacl -m u:harry:rw- /var/tmp/fstab
setfacl -m u:bruce:r-- /var/tmp/fstab
setfacl -m u:natasha:--- /var/tmp/fstab
getfacl /var/tmp/fstab
```

# You have successfully completed RHCSA Exam Question 8


---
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

## 2. Solution — Rocky Linux 9

### Step 1 — Check the accounts and ACL tools

On **Node1**, switch to root. Check the group and accounts created in Question 4.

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

If the `acl` package is missing, install it.

```bash
dnf install -y acl
```

### Step 2 — Copy the file

Use a fresh lab copy. If `/var/tmp/fstab` already exists, check it before replacing it. Apply all changes to the copy only.

```bash
cp -i /etc/fstab /var/tmp/fstab
ls -l /var/tmp/fstab
```

### Step 3 — Set the owner, group and base permissions

```bash
chown root:admins /var/tmp/fstab
chmod 664 /var/tmp/fstab
```

**Use `664` here.** The first `6` gives `root` read and write access. The second `6` gives `admins` the same access. The final `4` gives others read-only access. No digit includes execute permission.

### Step 4 — Set the three user ACLs

```bash
setfacl -m u:harry:rw- /var/tmp/fstab
setfacl -m u:bruce:r-- /var/tmp/fstab
setfacl -m u:natasha:--- /var/tmp/fstab
```

A named user’s ACL entry takes precedence over group membership. Even though Bruce and Natasha belong to `admins`, Bruce can only read the file and Natasha has no access.

---

## 3. Verification

### Step 5 — Check ownership and all ACL entries

```bash
ls -l /var/tmp/fstab
getfacl -p /var/tmp/fstab
```

Look for `-rw-rw-r--+` in the listing. The `+` indicates an extended ACL on this file. Compare the entries below by name. Their order can vary with user IDs.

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

Check both `group::rw-` and `mask::rw-`. The mask limits the access of named users and groups. A mask of `rw-` alone does not prove that `admins` can write.

### Step 6 — Test access without changing the file

Run this as root. Use `sarah` from Question 4 to test someone outside `admins`. The checks do not write to or execute the file.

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

**Expected output**

```text
harry rw-
bruce r--
natasha ---
sarah r--
```

A future user outside `admins` with no named ACL receives `other::r--` automatically. A new member of `admins` receives group access unless a named ACL overrides it.

---