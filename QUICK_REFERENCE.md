# 📌 Linux Command Quick Reference

A task-oriented companion to the chapters. Read the linked lesson before changing files or system state.

## 📝 How to use this page

- Examples target **Bash on GNU/Linux**. Optional tools and systemd may be unavailable.
- Commands with `sudo` require authorization. Practice system changes in a disposable VM.
- Substitute names such as `note.txt` and `archive.tar.gz` with your practice files. Examples are independent reminders, not a sequential script.
- `>` creates or truncates; `>>` appends. Review destination paths.
- `learner@server.example.test` is a placeholder for an authorized remote account and host.

## 01. Identify your Linux environment

[Fundamentals](01-introduction-to-linux/01-linux-fundamentals.md) · [Lab setup](01-introduction-to-linux/02-lab-setup.md)

| Task | Command | Read the result |
| --- | --- | --- |
| Identify the distribution | `cat /etc/os-release` | Distribution identity and release information. |
| Identify the kernel | `uname -r` | Kernel release, not distribution release. |
| Identify your account | `whoami` | Effective username. |
| Inspect identity and groups | `id` | UID, GID, and current memberships. |
| Create a practice directory | `mkdir -p "$HOME/linux-basics-lab"` | Creates the directory if needed. |

## 02. Navigate and use the shell

[Help](02-getting-started-with-the-terminal/01-shell-and-help.md) · [Paths and quoting](02-getting-started-with-the-terminal/02-paths-and-expansion.md) · [Pipelines](02-getting-started-with-the-terminal/03-redirection-and-pipelines.md)

| Task | Command | Remember |
| --- | --- | --- |
| Show your location | `pwd` | Relative paths begin here. |
| Change directory | `cd "$HOME/linux-basics-lab"` | Quote paths that can contain spaces. |
| Inspect a command | `type ls` or `command -v bash` | Check what the shell will resolve. |
| Read help | `man ls` or `help cd` | Use `help` for Bash builtins. |
| Redirect errors | `ls /missing-lab-path 2> errors.log` | Demonstrates a missing-path diagnostic. |
| Combine output streams | `ls /etc > output.log 2>&1` | Redirection order matters. |
| Inspect the previous exit status | `printf '%s\n' "$?"` | Run immediately after the command of interest. |

Use **Tab** for completion, **Ctrl+C** to interrupt, and **q** to leave pagers. `first_command | second_command` pipes standard output into standard input.

## 03. Work with files, links, and permissions

[Files](03-working-with-files-and-directories/01-files-and-directories.md) · [Search and archives](03-working-with-files-and-directories/02-search-links-and-archives.md) · [Permissions](03-working-with-files-and-directories/03-permissions-and-ownership.md)

| Task | Command | Remember |
| --- | --- | --- |
| List detailed entries, including hidden ones | `ls -la` | Names beginning with `.` are normally hidden. |
| Inspect one file | `stat note.txt` | Metadata includes size, owner, and permissions. |
| Identify file content type | `file note.txt` | Extensions alone do not determine format. |
| Copy with overwrite confirmation | `cp -i -- note.txt note-copy.txt` | `-i` prompts if the destination exists. |
| Rename with overwrite confirmation | `mv -i -- note-copy.txt renamed.txt` | A move changes the source pathname. |
| Find log files | `find . -type f -name '*.log' -print` | Quote the pattern so `find` receives it. |
| Restrict a file to its owner | `chmod 600 note.txt` | Owner read/write; no group/other access. |
| Inspect a compressed tar archive | `tar -tzf archive.tar.gz` | List contents before extracting. |

Directory execute permission controls traversal. Archive extraction, ownership changes, and file removal are explained in the lessons.

## 04. Inspect accounts and authorization

[Accounts](04-user-and-group-management/01-identity-and-accounts.md) · [Groups and sudo](04-user-and-group-management/02-groups-and-sudo.md)

| Task | Command | Remember |
| --- | --- | --- |
| Read your account record | `getent passwd "$(id -un)"` | Uses configured identity sources. |
| List active groups | `id -nG` | Existing sessions can retain old memberships. |
| Inspect allowed sudo commands | `sudo -l` | May require authentication. |
| Check sudoers syntax | `sudo visudo -c` | Administrator operation; does not edit policy. |

Use the guarded VM exercises for account creation and membership changes.

## 05. Query and manage packages

[Package concepts](05-package-management/01-packages-and-repositories.md) · [APT and DNF](05-package-management/02-apt-and-dnf.md)

Use your distribution's column and review each transaction before confirming.

| Task | Debian / Ubuntu | Fedora / RHEL family |
| --- | --- | --- |
| Search the catalog | `apt search tree` | `dnf search tree` |
| Read metadata | `apt show tree` | `dnf info tree` |
| Check local installation | `dpkg -l tree` | `rpm -q tree` |
| List installed package files | `dpkg -L tree` | `rpm -ql tree` |
| Refresh metadata | `sudo apt update` | `sudo dnf --refresh makecache` |
| Preview installation | `apt-get --simulate install tree` | `sudo dnf --assumeno install tree` |
| Install after review | `sudo apt install tree` | `sudo dnf install tree` |
| Upgrade installed packages | `sudo apt upgrade` | `sudo dnf upgrade` |

Refreshing metadata does not upgrade applications. DNF previews can update caches. Release upgrades require separate procedures; DNF4 and DNF5 also have command differences.

## 06. Edit text

[nano](06-text-editors/01-nano.md) · [Vim](06-text-editors/02-vim.md)

| Task | nano | Vim |
| --- | --- | --- |
| Open a practice file | `nano note.txt` | `vim note.txt` |
| Enter text | Type normally. | Press `i` for Insert mode. |
| Save | Ctrl+O, then Enter. | Esc, then `:w` and Enter. |
| Save and exit | Save, then Ctrl+X. | Esc, then `:wq` and Enter. |
| Exit without saving changes | Ctrl+X, then decline saving. | Esc, then `:q!` and Enter. |

Enter keystrokes inside the editor. Inspect saved changes with `diff -u before.txt after.txt`.

## 07. Inspect and process text

[Viewing and searching](07-data-processing/01-viewing-and-searching-text.md) · [Transforming data](07-data-processing/02-transforming-and-summarizing-text.md)

| Task | Command | Remember |
| --- | --- | --- |
| Read a large text file | `less events.log` | Search with `/pattern`; leave with `q`. |
| Show recent lines | `tail -n 20 events.log` | Use `tail -f` for a live view; stop with Ctrl+C. |
| Search literally with line numbers | `grep -n -F 'ERROR' events.log` | No regex interpretation with `-F`. |
| Count matching lines | `grep -c 'ERROR' events.log` | No-match status `1` is distinct from an error. |
| Count repeated values | `sort teams.txt \| uniq -c` | `uniq` groups adjacent equal lines. |
| Preview replacements | `sed 's/old/new/g' note.txt` | Prints the result; leaves the file unchanged. |
| Print a simple delimited field | `awk -F, '{print $1}' inventory.csv` | Not a complete CSV parser. |

## 08. Inspect the running system

[Processes](08-processes-and-services/01-processes-and-resources.md) · [Services](08-processes-and-services/02-services-and-logs.md) · [Storage and scheduling](08-system-administration/03-storage-and-scheduling.md)

| Task | Command | Remember |
| --- | --- | --- |
| List your processes | `ps -u "$(id -u)" -o pid,ppid,stat,comm` | Inspect identity before sending signals. |
| Observe resources | `top`, `free -h`, `uptime` | Load differs from CPU percentage. |
| List shell jobs | `jobs -l` | Shows this shell's jobs only. |
| List failed units | `systemctl --failed` | Requires a running systemd manager. |
| Read current-boot logs | `journalctl -b -n 30 --no-pager` | Access and retention can limit results. |
| Inspect storage | `df -h "$HOME"`, `df -i "$HOME"` | Check space and inodes. |
| Measure the practice directory | `du -sh "$HOME/linux-basics-lab"` | Directory usage differs from filesystem usage. |
| Find the containing filesystem | `findmnt --target "$HOME"` | Read-only mount inspection. |
| Inspect schedules | `crontab -l`, `systemctl list-timers --all` | Availability depends on the installed scheduler. |

## 09. Diagnose networking and transfer files

[Diagnostics](09-networking/01-networking-diagnostics.md) · [SSH and transfers](09-networking/02-ssh-and-transfers.md)

| Task | Command | Remember |
| --- | --- | --- |
| Inspect addresses | `ip -brief address` | Interface names vary. |
| Inspect default routes | `ip route show default` | This is the IPv4 route view. |
| Resolve a hostname | `getent ahosts example.com` | Uses system name-service configuration. |
| List TCP listeners | `ss -lnt` | A listener does not prove remote reachability. |
| Inspect HTTPS headers | `curl --head --max-time 15 https://example.com` | Requires network access; retain certificate verification. |
| Open an authorized remote shell | `ssh learner@server.example.test` | Verify the host fingerprint independently. |
| Transfer files interactively | `sftp learner@server.example.test` | `put` uploads; `get` downloads. |

## 10. Verify scripts and preserve evidence

[Shell scripting](10-best-practices/01-safe-shell-scripting.md) · [Maintenance](10-best-practices/02-troubleshooting-and-maintenance.md)

| Task | Command | Remember |
| --- | --- | --- |
| Check Bash syntax | `bash -n script.sh` | Checks syntax without running the script. |
| Record a checksum | `sha256sum archive.tar.gz > archive.tar.gz.sha256` | Creates or replaces the record. |
| Verify against that record | `sha256sum -c archive.tar.gz.sha256` | Detects changes; trust depends on the checksum source. |
| Compare a restored copy | `diff -r source restored/source` | A checksum alone does not prove restoration works. |

[Repository home](README.md) · [Glossary](GLOSSARY.md)
