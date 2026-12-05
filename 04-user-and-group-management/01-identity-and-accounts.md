# Identity and Accounts

## Objectives and prerequisites

Learn to identify the account running a command, interpret an account record, and understand the effect of common account-management commands. You need a Bash terminal and the permissions concepts from Chapter 03. Most of this lesson is read-only; the optional account lab changes a disposable VM.

## 1. Understand the identity model

A **user ID (UID)** is the numeric identity associated with an account. A **group ID (GID)** identifies a group. Names such as `learner` make those numbers easier to recognize, but file ownership is stored using numeric IDs. UID `0` identifies the privileged root identity.

An interactive account normally has a home directory and a login shell. Service accounts also have UIDs, but they may have no useful interactive shell or home directory. An account listed in the system is therefore not necessarily a person who can sign in.

## 2. Inspect your current identity

Run these commands as your normal user:

```bash
whoami
id
id -u
id -g
id -nG
groups
```

| Command | Meaning |
| --- | --- |
| `whoami` | Effective username used for permission checks. |
| `id` | UID, primary GID, and supplementary groups. |
| `id -u` | Effective numeric UID. |
| `id -g` | Effective primary GID. |
| `id -nG` | Group names for the current process. |
| `groups` | Groups associated with the current process. |

Illustrative output from `id`:

```text
uid=1000(learner) gid=1000(learner) groups=1000(learner),27(sudo)
```

Your numbers and group names will differ. Membership in a group named `sudo` is meaningful only when the system's sudo policy grants that group privileges.

## 3. Read account records with getent

```bash
getent passwd "$(id -un)"
getent passwd root
```

`getent` asks the system's configured identity databases. This can include local files and a directory service; reading `/etc/passwd` alone only shows local entries.

An example record is:

```text
learner:x:1000:1000:Lab User:/home/learner:/bin/bash
```

The seven colon-separated fields are username, password marker, UID, primary GID, comment, home directory, and login shell. On a typical shadow-password setup, `x` points to protected password information in `/etc/shadow`; it is not the account's password.

`/etc/passwd` is normally readable by ordinary users. `/etc/shadow` contains sensitive password hashes and account-aging information and has restricted access. Do not copy shadow contents into notes, tickets, or public repositories.

Check your home without assuming it is `/home/username`:

```bash
printf 'Home directory: %s\n' "$HOME"
ls -ld -- "$HOME"
```

## 4. Optional disposable VM lab — requires sudo

Take a VM snapshot first. These commands use a dedicated example account named `linuxlab-demo`. Continue only if that name is unused and this VM belongs to your lab.

```bash
if getent passwd linuxlab-demo >/dev/null; then
    printf '%s\n' 'Account already exists. Stop; do not modify it.'
else
    sudo useradd -m -U -s /bin/bash linuxlab-demo &&
    sudo passwd linuxlab-demo
fi
```

`-m` requests a home directory, `-U` a private primary group, and `-s` the login shell. This assumes `/bin/bash` exists. If account creation fails, investigate the error; do not continue to the following commands. A pre-existing group with the same name can also prevent creation.

`passwd` prompts interactively. Characters may not appear while typing; that is expected. Keep passwords out of command arguments and shell history. Debian and Ubuntu also provide the interactive `adduser` helper; its behavior differs from low-level `useradd`.

After successfully creating your own lab account, inspect it:

```bash
getent passwd linuxlab-demo
id linuxlab-demo
sudo passwd -S linuxlab-demo
```

The `passwd -S` status includes whether a usable password is set or locked; read `man passwd` for your installed version's status fields.

To demonstrate password locking on this lab account only:

```bash
sudo passwd -l linuxlab-demo
sudo passwd -S linuxlab-demo
sudo passwd -u linuxlab-demo
```

A locked password does **not** necessarily block SSH keys, existing sessions, or all other authentication methods. Account deactivation requires checking the system's authentication and session policies. This lab is not a complete offboarding procedure.

Retain this account for the next lesson. After completing the chapter, reverting your VM snapshot removes the practice changes.

## Common mistakes

| Mistake | Better approach |
| --- | --- |
| Assuming `$USER` always proves the effective identity. | Use `id` or `whoami`; environment variables can be changed. |
| Editing account databases directly. | Use account-management tools and their validation. |
| Treating every account as a human login. | Inspect its shell, purpose, and authentication policy. |
| Changing an existing account named like an example. | Stop and use a clean disposable VM. |

## Exercises

1. Display your UID and primary group name separately.
2. Locate your home directory and login shell in your `getent` record.
3. Explain why `passwd -l` alone is insufficient to guarantee complete access removal.
4. Optional: create the dedicated lab account, then verify its UID and home directory.

<details>
<summary>Sample solution</summary>

```bash
id -u
id -gn
getent passwd "$(id -un)"
```

The sixth and seventh fields of the account record contain its home directory and shell. Password locking changes password authentication; another mechanism such as an accepted SSH key may still permit access. For the optional exercise, follow the guarded creation sequence above, then run `id linuxlab-demo` and `getent passwd linuxlab-demo`.

</details>

## References

- [Linux manual: getent](https://man7.org/linux/man-pages/man1/getent.1.html)
- [Debian manual: passwd database format](https://manpages.debian.org/trixie/passwd/passwd.5.en.html)
- [Debian manual: useradd](https://manpages.debian.org/trixie/passwd/useradd.8.en.html)
- [Debian manual: passwd command](https://manpages.debian.org/trixie/passwd/passwd.1.en.html)
