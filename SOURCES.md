# 🛈 Sources and further reading

The course explanations, sample data, and exercises were written for this repository. The sources below support command semantics and provide deeper reference material. Each lesson also links to the manuals most relevant to its examples.

## 🔗 Use the installed documentation first

```bash
man ls
man 5 passwd
help cd
grep --help
```

`man 5 passwd` documents the account database format, while `man 1 passwd` documents the password-changing command. Bash builtins such as `cd` are documented by `help` and the Bash manual. Minimal installations may need the manual-page packages installed.

## 🔗 Linux foundations and learning environments

| Source | Use in this course |
| --- | --- |
| [Linux kernel project: About Linux](https://www.kernel.org/linux.html) | Distinguishing the kernel from a complete distribution |
| [Linux Foundation: Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/index.html) | Conventional purposes of system directories |
| [systemd project: os-release](https://www.freedesktop.org/software/systemd/man/latest/os-release.html) | Reading distribution identity and release information |
| [Ubuntu Desktop installation](https://ubuntu.com/tutorials/install-ubuntu-desktop) | Creating an Ubuntu learning environment |
| [Debian installation manuals](https://www.debian.org/releases/stable/installmanual) | Distribution-specific installation instructions |
| [Fedora installation guide](https://docs.fedoraproject.org/en-US/fedora/latest/install-guide/) | Distribution-specific installation instructions |
| [Microsoft: Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) | Linux setup on supported Windows systems |
| [Microsoft: WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment) | WSL accounts, filesystem placement, and environment choices |

## 🔗 Shells, files, permissions, and archives

| Source | Use in this course |
| --- | --- |
| [GNU Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html) | Shell syntax, expansion, variables, redirection, conditions, and scripts |
| [Bash: Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Pipeline execution and exit statuses |
| [Bash: Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html) | Single and double quotes and literal characters |
| [Bash: Special parameters](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html) | Arguments, `$?`, and related shell parameters |
| [Bash: Job control](https://www.gnu.org/software/bash/manual/html_node/Job-Control.html) | Foreground/background jobs and terminal signals |
| [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | File operations, ownership, permissions, text utilities, and checksums |
| [GNU Findutils manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html) | File searching and safe handling of matched paths |
| [GNU Tar manual](https://www.gnu.org/software/tar/manual/tar.html) | Archive creation, listing, and extraction |
| [GNU Gzip manual](https://www.gnu.org/software/gzip/manual/gzip.html) | Compression and decompression |
| [GNU Diffutils manual](https://www.gnu.org/software/diffutils/manual/html_node/index.html) | Comparing text and restored directory contents |

## 🔗 Accounts, privilege, and packages

| Source | Use in this course |
| --- | --- |
| [getent manual](https://man7.org/linux/man-pages/man1/getent.1.html) | Querying the configured account and host databases |
| [Debian: passwd database](https://manpages.debian.org/trixie/passwd/passwd.5.en.html) | Account-record fields and their meanings |
| [Debian: useradd](https://manpages.debian.org/trixie/passwd/useradd.8.en.html) | Creating a local demonstration account |
| [Debian: usermod](https://manpages.debian.org/trixie/passwd/usermod.8.en.html) | Supplementary groups and account changes |
| [Debian: passwd command](https://manpages.debian.org/trixie/passwd/passwd.1.en.html) | Password changes and lock behavior |
| [Sudo project: sudo](https://www.sudo.ws/docs/man/sudo.man/) | Privilege policy and command execution |
| [Sudo project: visudo](https://www.sudo.ws/docs/man/visudo.man/) | Editing and checking sudo policy |
| [Sudo project: sudoedit](https://www.sudo.ws/docs/man/sudoedit.man/) | Editing authorized files without running the editor as root |
| [Debian: apt](https://manpages.debian.org/trixie/apt/apt.8.en.html) | Interactive package searches, updates, installations, and removal |
| [Debian: apt-get](https://manpages.debian.org/trixie/apt/apt-get.8.en.html) | Transaction simulation and script-oriented package operations |
| [Debian: apt-secure](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html) | Repository authentication and trust |
| [Debian: dpkg-query](https://manpages.debian.org/trixie/dpkg/dpkg-query.1.en.html) | Installed-package and file-ownership queries |
| [DNF4 command reference](https://dnf.readthedocs.io/en/latest/command_ref.html) | DNF4 operations and update-check semantics |
| [DNF5 command reference](https://dnf5.readthedocs.io/en/latest/commands/index.html) | DNF5 operations and version-specific command names |
| [DNF5: check-upgrade](https://dnf5.readthedocs.io/en/latest/commands/check-upgrade.8.html) | Checking available updates and interpreting status `100` |
| [RPM manual](https://rpm.org/docs/6.0.x/man/rpm.8) | RPM package queries and signature-related options |

## 🔗 Editing and data processing

| Source | Use in this course |
| --- | --- |
| [GNU nano manual](https://www.nano-editor.org/dist/latest/nano.html) | Editing, saving, searching, and shortcut variations |
| [Vim user manual: First steps](https://vimhelp.org/usr_02.txt.html) | Modes, movement, saving, and exiting |
| [Vim user manual: Small changes](https://vimhelp.org/usr_04.txt.html) | Editing and undo operations |
| [Vim user manual: Making big changes](https://vimhelp.org/usr_10.txt.html) | Substitution and ranges |
| [GNU Grep manual](https://www.gnu.org/software/grep/manual/grep.html) | Fixed-text and regular-expression searches and exit statuses |
| [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html) | Line selection and substitutions |
| [GNU Awk manual](https://www.gnu.org/software/gawk/manual/html_node/index.html) | Fields, conditions, and aggregate calculations |
| [ShellCheck](https://www.shellcheck.net/) | Optional shell-script diagnostics |

The course's awk examples use simple features available in common awk implementations. The GNU Awk manual also documents extensions beyond those examples; check which implementation is installed before using an advanced feature.

## 🔗 Processes, services, logs, and storage

| Source | Use in this course |
| --- | --- |
| [procps manual: ps](https://man7.org/linux/man-pages/man1/ps.1.html) | Process listing and displayed fields |
| [procps manual: free](https://man7.org/linux/man-pages/man1/free.1.html) | Memory-use fields and available memory |
| [procps manual: uptime](https://man7.org/linux/man-pages/man1/uptime.1.html) | Uptime and load averages |
| [systemd: systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) | Service inspection, starting, and enablement |
| [systemd: journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) | Journal access and filtering |
| [systemd: timer units](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) | Timer scheduling and related services |
| [util-linux manual: lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) | Block-device inspection |
| [util-linux manual: findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) | Mount and filesystem inspection |
| [Cronie manual: crontab format](https://man7.org/linux/man-pages/man5/crontab.5.html) | Schedule fields, environment, and implementation behavior |

The man7 links in this table publish the corresponding upstream manual pages. The `crontab(5)` page describes a particular cron implementation; installed implementations and distribution defaults can differ.

## 🔗 Networking and remote access

| Source | Use in this course |
| --- | --- |
| [iproute2 manual: ip](https://man7.org/linux/man-pages/man8/ip.8.html) | Interfaces, addresses, and routing |
| [iproute2 manual: ss](https://man7.org/linux/man-pages/man8/ss.8.html) | Socket inspection and listeners |
| [iputils manual: ping](https://man7.org/linux/man-pages/man8/ping.8.html) | ICMP checks and their limits |
| [curl manual](https://curl.se/docs/manpage.html) | HTTP requests, diagnostics, and timeouts |
| [OpenSSH: ssh](https://man.openbsd.org/ssh) | Secure remote sessions and client options |
| [OpenSSH: ssh-keygen](https://man.openbsd.org/ssh-keygen) | Keys and fingerprints |
| [OpenSSH: scp](https://man.openbsd.org/scp) | File transfer syntax and current protocol behavior |
| [OpenSSH: sftp](https://man.openbsd.org/sftp) | Interactive file transfers and client options |
| [Ubuntu Server: OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) | Linux server package, service, and authentication context |
| [rsync manual](https://download.samba.org/pub/rsync/rsync.1) | Copy behavior, dry runs, and source-path semantics |

OpenBSD hosts the OpenSSH project's manuals. Your Linux distribution packages a particular portable OpenSSH version, so confirm the installed version's supported options and policy.

## 🔗 Repository maintenance

- [GitHub: Add locally hosted code](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
- [GitHub: Add files to a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
- [GitHub: License a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [Git documentation](https://git-scm.com/docs)

[Repository home](README.md) 
