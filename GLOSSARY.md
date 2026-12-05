# 📒 Linux Glossary

Definitions for the repository's main concepts. Use the [quick reference](QUICK_REFERENCE.md) and linked lessons for command examples and qualifications.

## 🏷️ Operating system and terminal

See [Linux fundamentals](01-introduction-to-linux/01-linux-fundamentals.md) and [the shell](02-getting-started-with-the-terminal/01-shell-and-help.md).

| Term | Definition |
| --- | --- |
| Linux kernel | The operating-system core that manages processes, memory, devices, and resource access. |
| Distribution | A maintained Linux system combining the kernel, programs, packages, and configuration. |
| User space | The execution environment for ordinary applications, separated from kernel execution. |
| Terminal | An interface for text input and output, commonly running a shell. |
| Shell | A command interpreter providing execution, variables, redirection, pipelines, and scripting. |
| Bash | A common shell whose scripting features are not all supported by `sh`. |
| Command | An instruction interpreted by the shell, invoking a builtin, function, or executable. |
| Environment variable | A named value passed to child processes, such as `PATH`. |
| PATH | Directories searched for executable commands; it does not list every installed program. |

## 🏷️ Paths, files, and storage

See [files and directories](03-working-with-files-and-directories/01-files-and-directories.md), [links](03-working-with-files-and-directories/02-search-links-and-archives.md), and [storage](08-system-administration/03-storage-and-scheduling.md).

| Term | Definition |
| --- | --- |
| Filesystem | A system for organizing files and metadata, exposed through the directory tree. |
| Path | A name locating a file or directory within the directory tree. |
| Absolute path | A path beginning at `/`, independent of the current working directory. |
| Relative path | A path interpreted from the working directory; `..` refers to its parent. |
| Working directory | The starting directory for relative paths; `pwd` shows the shell's current location. |
| Home directory | An account's personal directory, commonly available through the `$HOME` variable. |
| Root directory | `/`, the filesystem hierarchy's starting point; distinct from the root account. |
| Hidden file | A filename beginning with a dot; hiding does not restrict access. |
| Inode | A filesystem object recording metadata and content information; directory entries associate filenames. |
| Hard link | Another directory entry referring to the same underlying file on a filesystem. |
| Symbolic link | A special file containing a target path; it can point across filesystems. |
| Mount point | A directory where another filesystem becomes accessible within the directory tree. |
| Archive | A file packaging multiple entries and metadata; compression is a separate operation. |
| Checksum | A value calculated from data to detect changes; authenticity requires a trusted source. |

## 🏷️ Identity and access

See [permissions](03-working-with-files-and-directories/03-permissions-and-ownership.md) and [accounts](04-user-and-group-management/README.md).

| Term | Definition |
| --- | --- |
| UID | A numeric user identifier used in ownership and access decisions. |
| GID | A numeric group identifier used for primary and supplementary group membership. |
| Root account | The conventional administrative account with UID `0` and broad system privileges. |
| Ownership | The user and group associated with a filesystem object, affecting access checks. |
| Permissions | Access rules for reading, writing, and executing; directory execute permission permits traversal. |
| umask | A mask removing permission bits during creation; existing files remain unchanged. |
| sudo | A tool authorizing commands as another user according to configured policy. |

## 🏷️ Shell input, output, and patterns

See [quoting and expansion](02-getting-started-with-the-terminal/02-paths-and-expansion.md) and [redirection](02-getting-started-with-the-terminal/03-redirection-and-pipelines.md).

| Term | Definition |
| --- | --- |
| File descriptor | A process-local integer referencing an open resource; standard descriptors are `0`–`2`. |
| Standard input | Descriptor `0`, where a program normally reads input, including from pipes. |
| Standard output | Descriptor `1`, carrying regular output to a terminal, file, or pipe. |
| Standard error | Descriptor `2`, carrying diagnostics separately from regular output unless explicitly combined. |
| Redirection | Changing a command's input or output destination; `>` truncates and `>>` appends. |
| Pipe | A connection from one command's standard output to another's standard input. |
| Exit status | A numeric completion result; `0` usually means success, with command-specific exceptions. |
| Quoting | Shell syntax controlling interpretation: double quotes allow expansion; single quotes preserve literal text. |
| Glob | A shell filename-matching pattern, such as `*.log`, expanded before command execution. |
| Regular expression | A tool-interpreted matching language whose rules differ from shell filename patterns. |

## 🏷️ Processes, services, and software

See [system administration](08-processes-and-services/README.md) and [package management](05-package-management/README.md).

| Term | Definition |
| --- | --- |
| Process | A running program instance with execution state and resources; applications may contain several. |
| PID | A process identifier that can be reused after the process exits. |
| Job | A command or pipeline tracked by one interactive shell's job table. |
| Signal | A process notification such as SIGTERM; SIGKILL cannot be handled or ignored. |
| Service | A managed workload, often involving background processes or a one-time task. |
| systemd | A system and service manager used by many, but not all, distributions. |
| Unit | An object systemd manages, such as a service, socket, timer, or mount. |
| Cron | A scheduler running crontab commands as particular users at specified times. |
| Package | An installable collection of software files and metadata, often declaring dependencies. |
| Repository | A source of packages, or a version-controlled Git project, depending on context. |
| Dependency | Another software component or requirement needed by a package or service. |

## 🏷️ Networking and secure access

See [network diagnostics](09-networking/01-networking-diagnostics.md) and [SSH](09-networking/02-ssh-and-transfers.md).

| Term | Definition |
| --- | --- |
| IP address | An address identifying an interface within an IPv4 or IPv6 network. |
| Port | A transport-layer endpoint number; its existence does not prove application availability. |
| DNS | The distributed naming system providing domain records, including mappings to IP addresses. |
| Loopback | Networking within the local environment, commonly through `127.0.0.1` or `::1`. |
| Route | A traffic-forwarding rule; the default applies when no more-specific route matches. |
| SSH | A protocol for encrypted remote access that authenticates servers and users. |
| Public and private key | A cryptographic pair: keep the private key secret; distribute the public key. |
| Host fingerprint | A compact representation of a server's public key, verified through a trusted channel. |

[Repository home](README.md) · [Command quick reference](QUICK_REFERENCE.md)
