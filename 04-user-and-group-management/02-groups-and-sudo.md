# Groups and sudo

## Objectives and prerequisites

Understand group membership and the boundary between an ordinary shell and an administrative command. Complete [Identity and Accounts](01-identity-and-accounts.md) first. Read-only examples use your current account; the optional group lab requires the dedicated account created in that lesson.

## 1. Primary and supplementary groups

Every process has a primary group and can have supplementary groups. These identities are considered when checking group permissions on files. A newly created file normally receives the process's effective group, although a parent directory with the setgid bit can cause it to inherit the directory's group instead.

Inspect the current session:

```bash
id
id -gn
id -nG
getent group "$(id -gn)"
```

A group record resembles:

```text
linuxlab-team:x:1002:linuxlab-demo
```

Its fields are group name, password marker, numeric GID, and explicitly listed members. An empty final field does not prove that nobody uses the group: users whose primary group matches that GID need not appear in this list.

## 2. Optional disposable VM lab — requires sudo

Use only the `linuxlab-demo` account you created in the previous lesson. If you skipped account creation or found a pre-existing account, skip this section too. First confirm the expected identity:

```bash
getent passwd linuxlab-demo
id linuxlab-demo
```

Create a dedicated lab group only if that group name is unused:

```bash
if getent group linuxlab-team >/dev/null; then
    printf '%s\n' 'Group already exists. Stop; do not modify it.'
elif ! getent passwd linuxlab-demo >/dev/null; then
    printf '%s\n' 'Create the dedicated lab account first.'
else
    sudo groupadd linuxlab-team &&
    sudo usermod -aG linuxlab-team linuxlab-demo
fi
```

`-G` specifies supplementary groups. **`-aG` appends membership**; using `-G` without `-a` replaces the existing supplementary-group list. Omitting `-a` can remove important access unexpectedly.

Verify the account database:

```bash
id linuxlab-demo
getent group linuxlab-team
```

An already-running shell keeps its process credentials. Log out completely and start a new login session to use updated group memberships. `id username` can report newly configured membership while plain `id` in an old session still reports the old credentials. Opening a terminal inside the same desktop session may be insufficient.

For this lab, an administrator permitted to switch users can inspect a fresh process:

```bash
sudo -u linuxlab-demo id
```

This changes the identity of that one command. It does not change your parent shell's user.

## 3. Understand what sudo grants

`sudo` asks a policy whether your account may run a command as another user. Root is the default target in typical configurations. A password prompt usually asks for your own password, but policy can change authentication behavior.

Check the permissions available to you:

```bash
sudo -l
```

This may prompt for authentication. If access is denied, record the result and ask the administrator when the task actually requires privileges. `sudo` is not a general fix for a wrong path or an incorrectly owned personal file.

On Debian and Ubuntu, administrators often receive privileges through the `sudo` group. Fedora and RHEL-family installations commonly use `wheel`. These are conventions enforced by policy, not built-in guarantees attached to the names. This course does not add the practice user to either group.

## 4. Keep administrative scope small

If your VM policy permits it, compare the following:

```bash
id -un
sudo id -un
id -un
```

The middle command normally prints `root`; the final command still uses your original account. A root shell started with `sudo -i` is different: every subsequent command remains privileged until you leave that shell with `exit`. Prefer individual administrative commands while learning so each elevated action is visible.

After finishing administrative work, you can invalidate cached sudo authentication:

```bash
sudo -k
```

This does not remove your authorization or terminate a root shell that is already open.

## 5. Inspect policy safely

On a VM you administer, this command checks the sudoers configuration without opening an editor:

```bash
sudo visudo -c
```

For an authorized policy change, the administration tool is `sudo visudo`. It locks the configuration and checks syntax. Do not edit `/etc/sudoers` with an ordinary editor and hope a malformed rule will work. Syntax validity also does not prove that a rule grants appropriate privileges; a policy review must consider what permitted commands can do.

There is no need to change sudoers to finish this chapter. Keep the working administrative session available during any real policy maintenance.

## Common mistakes

| Symptom or mistake | Explanation or correction |
| --- | --- |
| New group does not appear in plain `id`. | Start a genuinely new login session. |
| `usermod -G` unexpectedly removes access. | Use `-aG` when adding supplementary membership. |
| A group named `wheel` appears to grant nothing. | The applicable policy may not authorize that group. |
| A whole terminal session is running as root. | Finish the administrative task and leave the root shell. |

## Exercises

1. Print your primary group and all active group memberships.
2. Explain why `getent group` can omit primary-group users from its final field.
3. Run `sudo -l`, if available, and identify whether you have any authorized commands.
4. Optional: add the dedicated lab user to the new lab group and verify membership in a fresh process.

<details>
<summary>Sample solution</summary>

```bash
id -gn
id -nG
sudo -l
```

Primary-group membership is also recorded in each user's account entry. Sudo permissions depend on the displayed policy; lack of sudo access is a valid outcome. For the optional lab, compare `id linuxlab-demo` with `sudo -u linuxlab-demo id`. Revert the VM snapshot after the chapter to remove the practice account and group.

</details>

## References

- [Debian manual: usermod](https://manpages.debian.org/trixie/passwd/usermod.8.en.html)
- [Debian manual: sudo](https://manpages.debian.org/trixie/sudo/sudo.8.en.html)
- [Sudo project: visudo manual](https://www.sudo.ws/docs/man/visudo.man/)
- [Linux manual: getent](https://man7.org/linux/man-pages/man1/getent.1.html)
