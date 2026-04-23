# Permissions

## chmod

The `chmod` command changes the permissions of files and directories.

**Examples:**

- `chmod 755 file` : Set permissions to rwxr-xr-x (user: rwx, group: rx, others: rx)
- `chmod u+x file` : Add execute permission for user
- `chmod g-w file` : Remove write permission for group
- `chmod a+r file` : Add read permission for all

## chown

The `chown` command changes the owner and group of files and directories.

**Examples:**

- `chown user file` : Change owner to 'user'
- `chown user:group file` : Change owner to 'user' and group to 'group'
- `chown -R user dir` : Change owner recursively for directory and contents