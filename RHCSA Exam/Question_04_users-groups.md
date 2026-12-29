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

## Solution — Rocky Linux 9

### 1. Switch to root on Node1

```bash
su -
```

### 2. Create the groups

Create `admins` with GID `3500`. Create `users` only if it does not already exist.

```bash
groupadd -g 3500 admins
getent group users || groupadd users
```

### 3. Create harry

Set UID `3455`, primary group `admins` and supplementary group `users`.

```bash
useradd -u 3455 -g admins -G users harry
```

### 4. Create natasha

Set UID `3456` and add both supplementary groups. Use a comma without spaces.

```bash
useradd -u 3456 -G admins,users natasha
```

### 5. Create sarah without an interactive shell

Set the shell to `nologin` and leave `sarah` out of `admins`.

```bash
useradd -s /sbin/nologin sarah
```

### 6. Create bruce and the home directory

Use lowercase `-m` to create the home directory explicitly. Use uppercase `-G` to add `bruce` to `admins`.

```bash
useradd -m -G admins bruce
```

### 7. Set the password for all four accounts

After all four accounts have been created successfully, run this loop on the practice VM. Use the shared password only for this lab.

```bash
for user in harry natasha sarah bruce
do
    printf '%s\n' 'password' | passwd --stdin "$user"
done
```

Check that all four password updates succeed.

---

## Verification

### 8. Check the groups and user IDs

```bash
getent group admins
getent group users
id harry
id natasha
id sarah
id bruce
```

| Account | Expected result |
|---|---|
| `harry` | UID `3455`, primary group `3500(admins)`, supplementary group `users` |
| `natasha` | UID `3456`, supplementary groups `admins` and `users` |
| `sarah` | Group list excludes `admins` |
| `bruce` | Group list includes `admins` |

Use `id harry` to confirm the primary group. The member list from `getent group admins` may omit `harry` because `admins` is his primary group.

### 9. Check Sarah’s shell and Bruce’s home directory

```bash
getent passwd sarah
ls -ld /home/bruce
```

- The last field for `sarah` should be `/sbin/nologin`.
- The directory `/home/bruce` should exist and belong to `bruce`.

### 10. Test access from a regular account

As root, switch to `harry`.

```bash
su - harry
```

As `harry`, try to switch to `sarah`. Enter `password` when prompted. No interactive shell should open.

```bash
su - sarah
```

From the same `harry` prompt, switch to `bruce`. Enter `password`, then run `whoami`.

```bash
su - bruce
```

```bash
whoami
```

If the output is `bruce`, run `exit` twice to return first to `harry` and then to root.

```bash
exit
exit
```
