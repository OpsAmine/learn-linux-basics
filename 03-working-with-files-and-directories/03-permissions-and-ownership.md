# Permissions and Ownership

**Prerequisites:** [File operations](01-files-and-directories.md). Use your ordinary account. The optional ownership repair example explicitly requires `sudo`.

**Objectives:** Read access modes, distinguish file and directory permissions, apply suitable modes, and understand ownership and creation defaults.

## 1. Prepare files you own

The setup replaces the two named sample files if they already exist.

```bash
perm_lab="$HOME/linux-basics-lab/permissions"
mkdir -p -- "$perm_lab"
printf 'Internal practice report\n' > "$perm_lab/report.txt"
printf '#!/usr/bin/env bash\nprintf "Hello from the lab\\n"\n' > "$perm_lab/hello.sh"
ls -ld -- "$perm_lab"
ls -l -- "$perm_lab/report.txt" "$perm_lab/hello.sh"
```

The initial modes depend on your current creation mask, possible default ACLs, and the filesystem. Do not expect every system to display the same initial mode.

## 2. Read the basic permission model

A mode such as `-rw-r-----` contains a type character followed by three permission groups: owner, group, and others. The example is a regular file whose owner can read and write, whose group can read, and whose remaining users have no access through these basic mode bits.

| Symbol | On a regular file | On a directory |
| --- | --- | --- |
| `r` | Read contents. | List entry names. |
| `w` | Modify contents. | Add, remove, or rename entries, normally together with `x`. |
| `x` | Execute the file, subject to other requirements. | Traverse/search the directory and access known entry names. |

Access to a path requires search permission on its parent directories. A readable file inside an inaccessible directory can still be unreachable. Deleting a file generally depends on the containing directory's permissions rather than the file's write bit; sticky directories and other security controls add restrictions.

The basic owner, group, and other categories are not simply added together. The system selects the applicable category. ACLs, SELinux or AppArmor policy, mount options, and other controls can also affect effective access.

## 3. Change permissions symbolically

As a file's owner, use `chmod` to set the required permissions:

```bash
chmod u=rw,go=r -- "$perm_lab/report.txt"
chmod u=rw,go= -- "$perm_lab/hello.sh"
chmod u+x -- "$perm_lab/hello.sh"
ls -l -- "$perm_lab/report.txt" "$perm_lab/hello.sh"
"$perm_lab/hello.sh"
```

`u` means owner, `g` means group, `o` means others, and `a` means all three. `+` adds bits, `-` removes bits, and `=` assigns the stated bits. Using an explicit category avoids surprising interactions with `umask` when the category is omitted.

The report is now readable by everyone but writable only by its owner. The script is readable, writable, and executable only by its owner. Running it prints `Hello from the lab` when execution is permitted by the filesystem and environment.

## 4. Use numeric modes

Permission bits have values: read is `4`, write is `2`, and execute is `1`. Add them within each category.

| Mode | Owner | Group | Others | Typical use |
| --- | --- | --- | --- | --- |
| `600` | Read/write | None | None | Private regular file. |
| `640` | Read/write | Read | None | File shared with its group. |
| `644` | Read/write | Read | Read | Nonsecret readable file. |
| `700` | Read/write/search | None | None | Private directory. |
| `750` | Read/write/search | Read/search | None | Directory accessible to its group. |
| `755` | Read/write/search | Read/search | Read/search | Publicly traversable directory. |

```bash
chmod 600 -- "$perm_lab/report.txt"
chmod 700 -- "$perm_lab"
stat -c '%a %U:%G %n' -- "$perm_lab" "$perm_lab/report.txt"
```

The GNU `stat` format prints numeric permissions, owner and group, and path. Avoid applying a single regular-file mode recursively to a directory tree: removing directory `x` can make files unreachable, while adding file `x` indiscriminately marks ordinary data as executable.

## 5. Understand owners and groups

```bash
id
id -un
id -gn
chgrp "$(id -gn)" -- "$perm_lab/report.txt"
```

`id` shows your user and group identities. The `chgrp` example sets the file's group to your primary group. An ordinary owner can usually change a file to a group they belong to. Changing its owner normally requires elevated privileges.

**Optional administrator example:** If this exact practice file was accidentally created as root, a permitted administrator can return it to the current learner:

```bash
sudo chown "$(id -un):$(id -gn)" -- "$perm_lab/report.txt"
ls -l -- "$perm_lab/report.txt"
```

The command substitutions run in your shell before `sudo`, so the requested owner and group refer to your current account. Do not run this from a root shell expecting it to select another learner automatically. Do not apply it recursively to system paths.

## 6. Control defaults with `umask`

`umask` masks permission bits when a program creates a new object. It is a bit mask, not ordinary decimal subtraction. Typical creation requests begin with `666` for data files and `777` for directories; `umask` then clears selected bits. Programs and default ACLs can affect the final result.

```bash
umask
(
    umask 077
    if private_dir=$(mktemp -d "$perm_lab/private.XXXXXX"); then
        printf 'Private sample\n' > "$private_dir/note.txt"
        ls -ld -- "$private_dir"
        ls -l -- "$private_dir/note.txt"
    fi
)
```

The subshell confines the changed mask to this example. The `if` block runs only when directory creation succeeds. `mktemp` itself creates a private directory; the newly created note is normally `600`. A common `022` mask yields regular files `644` and directories `755`; `027` normally yields `640` and `750`. Changing `umask` does not repair permissions on existing files.

## Common mistakes

- **Granting every user every permission to fix an error:** Identify the required owner, group, path component, and operation first.
- **Setting a directory to `644`:** Its missing search permission prevents normal access through it.
- **Expecting a `.sh` extension to make a script executable:** Filename suffixes do not set permission bits.
- **Ignoring additional access controls:** A `+` in `ls -l` can indicate an ACL. Investigate policy rather than disabling it.

## Practice

1. Give the report mode `640` and verify it.
2. Give the practice directory mode `750`.
3. Remove execute permission from the script, then restore it for its owner only.
4. Predict the usual new-file and new-directory modes under `umask 027`.

<details>
<summary>Example solution</summary>

```bash
chmod 640 -- "$perm_lab/report.txt"
chmod 750 -- "$perm_lab"
chmod a-x -- "$perm_lab/hello.sh"
chmod u+x -- "$perm_lab/hello.sh"
stat -c '%a %n' -- "$perm_lab" "$perm_lab/report.txt" "$perm_lab/hello.sh"
```

The modes are `750`, `640`, and `700` after following this lesson in order. With ordinary `666` and `777` creation requests and no modifying default ACL, a mask of `027` produces a regular file with `640` and a directory with `750`.

</details>

## References

- [GNU Coreutils: file permissions](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html)
- [GNU Coreutils: `chmod`](https://www.gnu.org/software/coreutils/manual/html_node/chmod-invocation.html)
- [GNU Coreutils: `chown`](https://www.gnu.org/software/coreutils/manual/html_node/chown-invocation.html)
- [GNU Coreutils: `chgrp`](https://www.gnu.org/software/coreutils/manual/html_node/chgrp-invocation.html)
- [GNU Bash: Bourne shell builtins, including `umask`](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html)
