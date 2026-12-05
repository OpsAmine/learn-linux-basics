# 01.1 — Linux fundamentals

## Objectives and prerequisites

After this lesson, you can explain the parts of a Linux system, identify the system in front of you, and recognize the main filesystem directories. No previous command-line experience is required. If you do not have Linux available yet, read the concepts and complete [the setup lesson](02-lab-setup.md) before running the examples.

All commands in this lesson inspect information. They do not require `sudo`.

## 1. Understand the main components

Strictly speaking, Linux is the **kernel**: the component that manages processes, memory, devices, and access to hardware. In everyday conversation, “Linux” also describes an operating system built around that kernel.

A **distribution** combines the kernel with tools, libraries, a package manager, configuration, and often a desktop. Ubuntu, Debian, and Fedora are distributions. Their command-line fundamentals overlap, but software packaging and some administration defaults differ. [The kernel project's introduction](https://www.kernel.org/linux.html) explains why beginners normally install a distribution rather than a kernel alone.

| Component | Purpose | Example |
| --- | --- | --- |
| Kernel | Coordinates resources and provides system interfaces | Linux |
| Shell | Interprets command lines and runs programs | Bash |
| Terminal | Accepts keyboard input and displays a text session | A desktop terminal window or an SSH terminal |
| Utilities | Perform individual tasks | `ls`, `cp`, `grep` |
| Service manager | Starts and supervises background services on many distributions | systemd |
| Package manager | Installs software and resolves dependencies | APT or DNF |
| Desktop environment | Provides a graphical workspace, when installed | GNOME or KDE Plasma |

A graphical desktop is optional. The same server can be managed locally from a console or remotely through SSH. The terminal does not interpret most shell syntax itself; the shell does.

## 2. Identify your environment

Open a terminal and run these lines one at a time:

```bash
whoami
pwd
uname -s
uname -r
cat /etc/os-release
```

- `whoami` prints the effective username used for commands in this session.
- `pwd` prints your current working directory.
- `uname -s` identifies the kernel family, normally `Linux` here.
- `uname -r` prints the kernel release, not the distribution release.
- `/etc/os-release` records distribution information. `PRETTY_NAME` is intended for display; `ID` and, where present, `VERSION_ID` are useful for identification.

Example output from `pwd` might be `/home/amina`. Your account name and path will differ. Reading [the os-release format](https://www.freedesktop.org/software/systemd/man/latest/os-release.html) is useful when a command behaves differently across distributions.

Check Bash separately:

```bash
bash --version
printf '%s\n' "$SHELL"
```

`$SHELL` usually contains the account's configured login shell. It does **not** prove that the current terminal is running that shell. If your current shell is different, run `bash` to start a Bash session; run `exit` later to leave that session.

## 3. Understand users and privileges

Linux separates users and assigns ownership and permissions to files. An ordinary user normally works in their own home directory. The administrative account, `root`, has broad privileges and a user ID of `0`.

```bash
id
printf '%s\n' "$HOME"
```

`id` shows your user ID, primary group, and supplementary groups. `$HOME` expands to your home directory. A user's home is commonly `/home/username`, but other layouts are valid.

`sudo` runs an authorized command as another user, normally root. It is a privilege boundary, not a general remedy for errors. Chapters 03 and 04 explain permissions and sudo policy. Do the file exercises as your normal user so you retain ownership of your work.

## 4. Read the filesystem layout

Linux presents files under a single directory hierarchy beginning at `/`, called the **root directory**. A mounted storage device appears at a location in that hierarchy.

| Path | Typical purpose |
| --- | --- |
| `/` | Top of the entire directory hierarchy |
| `/home` | Home directories for ordinary users on many systems |
| `/root` | The root account's home directory; different from `/` |
| `/etc` | System-wide configuration |
| `/usr` | Most installed commands, libraries, and shared program data |
| `/usr/local` | Software installed locally by the administrator |
| `/var` | Data that changes during operation, such as logs and caches |
| `/tmp` | Temporary files; retention depends on system policy |
| `/run` | Runtime state, normally recreated at boot |
| `/dev` | Device interfaces |
| `/proc` | Virtual information about processes and the kernel |
| `/sys` | Virtual interfaces describing devices and kernel subsystems |
| `/boot` | Boot-related files |
| `/mnt`, `/media` | Common mount locations; exact use varies |

This is an orientation map, not a requirement that every system use an identical layout. For example, `/bin` and `/sbin` are symbolic links into `/usr` on many modern distributions. The [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/index.html) describes the conventional roles.

Inspect directories without modifying them:

```bash
ls /
ls -ld /etc /usr /var /tmp
```

`ls -ld` shows the directory entries themselves. Without `-d`, `ls` normally lists their contents.

## 5. Recognize naming rules

Linux filenames are generally case-sensitive: `Notes.txt` and `notes.txt` can be different files. A name beginning with `.` is hidden from the default `ls` listing, but it is not encrypted or protected by that dot.

Filename extensions are conventions, not a reliable way to establish file type. `file document.txt` inspects content and other characteristics to describe a file. Paths use `/`; they do not use Windows drive-letter syntax.

## Common mistakes

| Mistake | Correction |
| --- | --- |
| Treating a kernel version as an Ubuntu or Fedora release | Read `/etc/os-release` for distribution identity. |
| Confusing `/root` with `/` | `/root` is one account's home; `/` contains the whole hierarchy. |
| Assuming a desktop is necessary | A terminal session is enough for this course. |
| Assuming every Linux installation includes every command | Minimal systems may omit optional packages. Check chapter 05. |
| Storing important work only in `/tmp` | Use your home directory; temporary files can be removed automatically. |

## Exercises

1. Display your username and home directory.
2. Identify your distribution and kernel release. Explain why they have different version numbers.
3. Show information about `/etc` and `/var` without listing everything inside them.
4. Explain why seeing a shell prompt does not mean you have administrative privileges.

<details>
<summary>Sample solution</summary>

```bash
whoami
printf '%s\n' "$HOME"
cat /etc/os-release
uname -r
ls -ld /etc /var
id
```

The distribution selects and packages a kernel alongside many other components, so its release number is independent of the kernel's. A prompt is simply the shell's input indicator; `id` reveals your actual identity.

</details>

## References

- [Linux kernel project: About Linux](https://www.kernel.org/linux.html)
- [systemd project: os-release](https://www.freedesktop.org/software/systemd/man/latest/os-release.html)
- [Linux Foundation: Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/index.html)
- [GNU Bash: What is a shell?](https://www.gnu.org/software/bash/manual/html_node/What-is-a-shell_003f.html)

---

[Previous: Chapter overview](README.md) · [Chapter index](README.md) · [Next: Lab setup](02-lab-setup.md)
