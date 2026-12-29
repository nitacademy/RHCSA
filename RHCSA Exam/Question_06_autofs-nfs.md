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

## Solution — Node1 as the NFS client · Rocky Linux 9

**Where to start** — If the NFS server is ready, start here. If you are building the two-VM lab, complete the **Node2 bonus** at the end first. Both machines need working DNF repositories as in Question 2.

| NFS server directory | Path to access on Node1 |
|---|---|
| `/exports/home/john` | `/homes/remote/john` |
| `/exports/home/mary` | `/homes/remote/mary` |

### 1. Install the client tools

On **Node1**, switch to root and install both packages.

```bash
su -
```

```bash
dnf install -y autofs nfs-utils
```

### 2. Check the NFS server

For the exam, use `server.example.com`. For the bonus lab, replace that hostname with **Node2’s actual IP address** in this step and in Step 4.

```bash
showmount -e server.example.com
```

Look for `/exports/home`. An NFSv4-only server may not support `showmount`. In that case, use the access tests in Steps 6 and 7 to verify the supplied export.

### 3. Set the mount path and the 60-second idle timeout

```bash
vi /etc/auto.master
```

Add the following line once. If an entry for `/homes/remote` already exists, edit that entry. Leave the other lines in place.

```text
/homes/remote  /etc/auto.remote  --timeout=60
```

In `vi`, press **i** to edit. To save and exit, press **Esc**, type `:wq` and press **Enter**.

### 4. Create the indirect map

```bash
vi /etc/auto.remote
```

Save this single line in the file. The `*` matches the name requested on Node1. The `&` inserts that same name into the server path.

```text
*  -fstype=nfs,rw  server.example.com:/exports/home/&
```

For example, accessing `/homes/remote/john` requests `/exports/home/john` from the server. Keep the final `&`. Do not create the individual mount points, run a manual mount or add these NFS paths to `/etc/fstab`.

### 5. Enable autofs at boot and load the maps

```bash
systemctl enable autofs
systemctl restart autofs
systemctl is-enabled autofs
systemctl is-active autofs
```

The last two commands should return `enabled` and `active`. The saved maps and enabled service keep the configuration in place after reboot.

---

## Verification — Node1

### 6. Trigger John’s mount

The parent directory may look empty before the first access. Request John’s path directly, then inspect the active NFS mounts.

```bash
ls -la /homes/remote/john
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/'
```

On a fresh lab, only John’s NFS mount should appear.

### 7. Trigger Mary’s mount and check the files

```bash
ls -la /homes/remote/mary
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/'
```

Mary’s path should now appear. If you used the **Node2 bonus**, read both test files.

```bash
cat /homes/remote/john/file1.txt
cat /homes/remote/mary/file2.txt
```

```text
John's home directory from Node2
Mary's home directory from Node2
```

### 8. Verify automatic unmounting

Close files and leave both home directories in every terminal. Wait 60 seconds without accessing either directory.

```bash
cd /
sleep 60
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/'
```

**Expected result** — No matching NFS mounts remain after autofs completes its idle check. If a path still appears, wait briefly and repeat only the `findmnt` command. Running `ls` on a user’s path will mount it again.

### 9. Confirm persistence after a lab reboot

When ready to reboot Node1, keep the NFS server running.

```bash
reboot
```

Log back in and verify that accessing a user’s directory triggers a new mount.

```bash
systemctl is-active autofs
ls -la /homes/remote/mary
findmnt -rn -t nfs,nfs4 -o TARGET,SOURCE | grep '^/homes/remote/mary '
```

---

## Bonus — Configure Node2 as the NFS server

### B1. Identify both IP addresses

Run this on **each node**. Note the IPv4 addresses on the network connecting the two VMs. Omit the prefix such as `/24`.

```bash
ip -br -4 address
```

- **Node1 IP** goes in Node2’s `/etc/exports`.
- **Node2 IP** replaces `server.example.com` on Node1.

### B2. Install NFS tools on Node2

Run the remaining bonus commands on **Node2**.

```bash
su -
```

```bash
dnf repolist
dnf install -y nfs-utils firewalld
```

### B3. Create the demonstration directories and test files

Use fresh lab directories. These files demonstrate mounting and reading. They do not create login accounts for John or Mary.

```bash
(
umask 022
mkdir -p /exports/home/john /exports/home/mary
printf '%s\n' "John's home directory from Node2" > /exports/home/john/file1.txt
printf '%s\n' "Mary's home directory from Node2" > /exports/home/mary/file2.txt
)
```

### B4. Export the parent directory to Node1

```bash
vi /etc/exports
```

Add this line, replacing the example `172.16.13.50` with **Node1’s IP**. Keep the opening parenthesis directly next to the IP address.

```text
/exports/home  172.16.13.50(rw,sync,root_squash)
```

Save the file. Enable the server, apply the export and check that the output lists `/exports/home` for Node1.

```bash
systemctl enable --now nfs-server
exportfs -rav
exportfs -v
showmount -e localhost
```

### B5. Allow NFS and export discovery through the lab firewall

```bash
systemctl enable --now firewalld
firewall-cmd --get-active-zones
```

Replace `public` with the zone of Node2’s lab interface if different. This lab uses `rpc-bind` and `mountd` for the remote `showmount` check.

```bash
for service in nfs mountd rpc-bind
do
    firewall-cmd --permanent --zone=public --add-service="$service"
done
firewall-cmd --reload
firewall-cmd --zone=public --list-services
```

Confirm that all three services appear. Return to **Node1, Step 1** and use Node2’s IP in Steps 2 and 4.
