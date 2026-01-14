Here is a structured Markdown file designed for a GitHub repository. It organizes the "Identity & Access" documentation into a clean, navigable format suitable for a Knowledge Base (KB).

---

# Linux Identity & Access Management

This module covers the core concepts of Linux user management, group administration, privilege delegation, and file system security (permissions, ACLs, and auditing).

## Table of Contents

* [User Management](https://www.google.com/search?q=%23user-management)
* [Password Policies & Aging](https://www.google.com/search?q=%23password-policies--aging)
* [Group Administration](https://www.google.com/search?q=%23group-administration)
* [Privilege Delegation (Sudo)](https://www.google.com/search?q=%23privilege-delegation-sudo)
* [File System Permissions](https://www.google.com/search?q=%23file-system-permissions)
* [Access Control Lists (ACLs)](https://www.google.com/search?q=%23access-control-lists-acls)
* [Special Permissions](https://www.google.com/search?q=%23special-permissions)
* [Auditing](https://www.google.com/search?q=%23auditing)

---

## User Management

Linux divides identity into owners, individual users, groups, and the world.

### User Identification

Use the `id` command to view user identity information.

* **UID (User ID):**
* 
`0`: Root (Superuser).


* 
`< 1000`: Special system accounts.


* 
`1000+`: Standard users.




* 
**GID (Group ID):** The primary group ID usually mirrors the UID (private group) to maintain data privacy.



### Creating Users (`useradd`)

**Standard Syntax:** `useradd [options] username`

| Flag | Description | Example |
| --- | --- | --- |
| `-c` | Comment/Full Name 

 | `-c "Test Account"` |
| `-u` | Set specific UID 

 | `-u 5002` |
| `-M` | Do **not** create home directory 

 | `-M` |
| `-N` | Do **not** create a private group 

 | `-N` |
| `-g` | Set Primary Group 

 | `-g user1` |
| `-G` | Add Secondary Groups 

 | `-G sales,hr` |
| `-s` | Set Default Shell 

 | `-s /bin/sh` |

**Example Command:**

```bash
useradd -c "test account" -u 5002 -M -N -g user1 -G sales,hr -s /bin/sh ahmed

```

### Bulk User Creation

To create users in bulk, use the `newusers` command with a text file.

* 
**File Syntax:** `LoginName:Password:UID:GID:Comment:home_dir:Shell:Name`.


* 
**Example Entry:** `user001:user001:1002:1002:user01/home/user01:/bin/bash`.



### User Defaults

* 
**Configuration Files:** Defaults are stored in `/etc/login.defs` and `/etc/default/useradd`.


* 
**Skeleton Directory:** `/etc/skel` is used to populate new home directories with default files.



---

## Password Policies & Aging

### Managing Passwords

* 
**Set Password:** `passwd user1`.


* 
**Check Status:** `passwd -S username`.


* 
**Quality Config:** Stored in `/etc/security/pwquality.conf`. Use `pwscore` to check quality (0-100).



### Account Aging (`chage`)

The `chage` command controls password expiration and validity.

**Example:**

```bash
chage -d 0 -M 42 -m 2 -W 4 -E 2024-12-31 user1

```

| Flag | Meaning | Details |
| --- | --- | --- |
| `-d 0` | Last Change Date | Setting to 0 forces a password change on next login.

 |
| `-M` | Max Days | Max days a password is valid (expiration).

 |
| `-m` | Min Days | Min days before a password can be changed again.

 |
| `-W` | Warning Days | Days to warn user before expiration.

 |
| `-E` | Expiration Date | Date after which the account is disabled (YYYY-MM-DD).

 |

### Locking & Deleting

* 
**Lock Account:** `usermod -L username`.


* 
**Unlock Account:** `usermod -U username`.


* 
**Block Shell:** `chsh -s /sbin/nologin username`.


* 
**Delete User:** `userdel -r username` (removes home directory).



---

## Group Administration

### Local Group Management

* 
**Create Group:** `groupadd groupname` (e.g., `groupadd -g 555 admins`).


* **Modify Group:**
* Rename: `groupmod -n newname oldname`.


* Change GID: `groupmod -g 1100 groupname`.




* 
**Delete Group:** `groupdel groupname`.



### Managing Membership

#### Using `usermod`

* 
**Overwrite Secondary Groups:** `usermod -G groupname user` (Removes user from other secondary groups).


* 
**Append Secondary Group:** `usermod -aG groupname user` (Adds without removing existing groups).



#### Using `gpasswd`

* 
**Add Member:** `gpasswd -a user group`.


* 
**Remove Member:** `gpasswd -d user group`.


* 
**Set Admin:** `gpasswd -A user group`.


* 
**Set List:** `gpasswd -M user1,user2 group` (Overwrites list).



### Viewing Membership

* 
`groups username`: Show groups for a user.


* 
`groupmems -lg groupname`: List members of a group.


* 
`lid -g groupname`: Display members of a group.



---

## Privilege Delegation (Sudo)

Aligns Linux policies with Cloud IAM roles.

* 
**Edit Config:** Always use `visudo` to edit `/etc/sudoers`.


* 
**Enable Wheel:** Enable `%wheel ALL=(root) ALL` and add users to the `wheel` group.


* 
**Disable Timeout:** Set `timestamp_timeout=0` to prevent password reprompt.



---

## File System Permissions

Control access to files using Read, Write, and Execute permissions.

### Permission Structure

Permissions are viewed using `ls -l`.

| Type | Letter | Numeric | File Effect | Directory Effect |
| --- | --- | --- | --- | --- |
| **Read** | `r` | 4 | View contents (`cat`) 

 | List contents (`ls`) 

 |
| **Write** | `w` | 2 | Modify contents (`vim`) 

 | Create/Remove files (`mkdir`) 

 |
| **Execute** | `x` | 1 | Run program/script 

 | Enter directory (`cd`) 

 |

### Modifying Permissions (`chmod`)

**Symbolic Mode:**

* `u` (user), `g` (group), `o` (other), `a` (all).
* `+` (add), `-` (remove), `=` (set).
* 
*Example:* `chmod uo+x, g-w file01`.



**Numeric Mode:**

* Sum of values (4+2+1).
* 
*Example:* `chmod 755 file01` (User: rwx, Group: rx, Other: rx).



### Ownership & Umask

* 
**Change Owner:** `chown user1 file`.


* 
**Change Group:** `chgrp group1 file` or `chown :group1 file`.


* 
**Recursive:** `chown -R user:group directory/`.


* **Umask:** Sets default permissions (Default: 0666 files, 0777 dirs). `umask 027` modifies these defaults.



---

## Access Control Lists (ACLs)

ACLs provide flexible permissions beyond the standard Owner/Group/Other model.

### Basic ACL Commands

* 
**Set ACL:** `setfacl -m u:user:rw file`.


* 
**View ACL:** `getfacl file`.


* 
**Remove Specific ACL:** `setfacl -x u:user file`.


* 
**Remove All ACLs:** `setfacl -b file`.



### Default ACLs

Used on directories to ensure new files inherit specific permissions.

* 
**Command:** `setfacl -m d:u:user:rwx /directory`.



---

## Special Permissions

| Name | ID | Symbolic | Effect on File | Effect on Directory |
| --- | --- | --- | --- | --- |
| **SUID** | 4 | `s` (User) | Execute as file owner 

 | N/A |
| **SGID** | 2 | `s` (Group) | Execute as group member 

 | New files inherit dir group 

 |
| **Sticky** | 1 | `t` (Other) | N/A | Only owner/root can delete files 

 |

* 
**Set SUID:** `chmod 4755 file` or `chmod u+s file`.


* 
**Set SGID:** `chmod 2755 dir` or `chmod g+s dir`.


* 
**Set Sticky:** `chmod 1755 dir` or `chmod +t dir`.



---

## Auditing

To audit permission changes and file access:

1. 
**Install/Start:** `yum install audit` / `systemctl start auditd`.


2. 
**Set Rule:** `auditctl -w /path -p a -k key_name`.


3. 
**Search Logs:** `ausearch -k key_name`.


4. 
**Persist Rules:** Add to `/etc/audit/rules.d/audit.rules`.
