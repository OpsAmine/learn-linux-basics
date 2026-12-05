<p align="center">
  <img src="assets/banner.svg" alt="Linux Basics" width="100%">
</p>

# 💻 Linux Basics

## A practical command-line foundation for beginners

Learn Linux by understanding commands, running focused examples, and checking the result. This repository provides a structured path from your first terminal session to everyday file management, account administration, package management, text processing, system inspection, and networking.

The material is written for beginners who want technically accurate explanations and practical skills they can reuse. Each lesson explains the purpose of a command, its important options, the expected result, and common mistakes. Exercises include sample solutions so you can practice independently.

**Start here:** [Introduction to Linux](01-introduction-to-linux/README.md)  

## Contents

- [Who this is for](#who-this-is-for)
- [What you will learn](#what-you-will-learn)
- [Course chapters](#course-chapters)
- [Prerequisites and compatibility](#prerequisites-and-compatibility)
- [Start in five minutes](#start-in-five-minutes)
- [How to use the lessons](#how-to-use-the-lessons)
- [Command conventions](#command-conventions)
- [Practice and administrator access](#practice-and-administrator-access)
- [Suggested learning paths](#suggested-learning-paths)
- [Repository guide](#repository-guide)
- [Frequently asked questions](#frequently-asked-questions)
- [Sources and verification](#sources-and-verification)
- [Contributing and publishing](#contributing-and-publishing)

## Who this is for

- New Linux users learning how to work in a terminal.
- Students preparing for hands-on system administration.
- Developers who want to understand their Linux development environment.
- Junior support, infrastructure, and DevOps engineers building operational foundations.
- Windows users learning through a Linux VM or WSL.

No previous Linux experience is assumed. Familiarity with files and folders is enough to begin. Shell scripting is introduced near the end, after the commands it uses have been explained.

## What you will learn

By completing the course and exercises, you should be able to:

1. Identify your distribution, kernel, user account, and working directory.
2. Navigate the filesystem and find help for unfamiliar commands.
3. Create, copy, move, inspect, search, archive, and restore files.
4. Explain file ownership, directory traversal, and basic permissions.
5. Inspect users and groups and perform controlled account changes in a lab.
6. Query, install, update, and remove software using the correct package manager.
7. Edit text with Nano and Vim.
8. Combine commands with redirection and pipelines to process text.
9. Inspect processes, resource use, services, logs, filesystems, and scheduled jobs.
10. Diagnose basic network problems and use SSH and file-transfer tools.
11. Write a small Bash script with explicit inputs and error handling.
12. Investigate a problem, make a controlled change, and verify the outcome.

## Course chapters

The course has **10 chapters and 23 lessons**. Each chapter has its own index, and every lesson links to the surrounding material.

| Chapter | Main topics | Lessons |
| --- | --- | ---: |
| [01. Introduction to Linux](01-introduction-to-linux/README.md) | Kernel and distributions, users, filesystem layout, lab setup, WSL | 2 |
| [02. Getting started with the terminal](02-getting-started-with-the-terminal/README.md) | Bash, help, paths, quoting, variables, wildcards, streams, pipes | 3 |
| [03. Working with files and directories](03-working-with-files-and-directories/README.md) | Files, searching, links, archives, ownership, permissions, umask | 3 |
| [04. User and group management](04-user-and-group-management/README.md) | Identity, account records, users, groups, sudo, least privilege | 2 |
| [05. Package management](05-package-management/README.md) | Packages, repositories, APT, DNF, dpkg, RPM, update workflows | 2 |
| [06. Text editors](06-text-editors/README.md) | Nano, Vim, editing, searching, substitutions, saving, exiting | 2 |
| [07. Data processing](07-data-processing/README.md) | Reading logs, grep, sort, uniq, cut, tr, sed, awk | 2 |
| [08. System administration](08-system-administration/README.md) | Processes, job control, resources, services, logs, storage, scheduling | 3 |
| [09. Networking](09-networking/README.md) | Addresses, routes, DNS, ports, HTTP, SSH, SCP, SFTP, rsync | 2 |
| [10. Best practices](10-best-practices/README.md) | Bash scripts, troubleshooting, configuration changes, backup verification | 2 |

Afterward, complete the [final lab](labs/01-capstone.md) to inspect fictional application data, produce a report, apply permissions, and verify an archive through restoration.

## Prerequisites and compatibility

You need a Linux terminal and a normal user account. A disposable Linux VM gives the broadest coverage. WSL is useful for most command-line lessons, and an existing workstation is sufficient for exercises that stay inside your own practice directory.

| Area | Assumption or variation |
| --- | --- |
| Shell | Examples use Bash. Bash-specific syntax is not guaranteed to work with `sh`, Fish, or another shell. |
| Core tools | Examples target GNU/Linux utilities. macOS/BSD options and BusyBox implementations can differ. |
| Package families | APT examples are for Debian/Ubuntu; DNF/RPM examples are for Fedora/RHEL-family systems. |
| Services | `systemctl` and `journalctl` require a suitable systemd environment. Containers and some WSL configurations may differ. |
| Optional tools | Editors, `curl`, `rsync`, DNS tools, `lsof`, and others may require package installation. |
| Administrator access | Used only where stated. Ordinary file and text exercises do not need sudo. |
| Remote access | SSH exercises require an authorized lab host and account; example addresses are placeholders. |

The lessons distinguish stable command concepts from distribution-specific details. Check the installed command's `--help` or manual when a flag, package, unit name, or default differs. This is a GNU/Linux course; a familiar command name on another operating system may have a different implementation.

See [lab setup](01-introduction-to-linux/02-lab-setup.md) for environment choices and first-run checks. Internet access is needed for package downloads and external network exercises, but the file and text labs work offline once their tools are installed.

## Start in five minutes

Open a **Linux Bash terminal**, then execute these lines one at a time:

```bash
whoami
pwd
cat /etc/os-release
mkdir -p "$HOME/linux-basics-lab"
cd "$HOME/linux-basics-lab"
printf 'My first Linux practice file\n' > first-note.txt
cat first-note.txt
ls -l first-note.txt
```

This identifies your environment, creates a practice directory in your home, writes a small file, reads it, and inspects its metadata. The `>` operator replaces `first-note.txt` if that sample file already exists. The surrounding lessons explain every part of these commands.

Continue with [chapter 01](01-introduction-to-linux/README.md), followed by [terminal fundamentals](02-getting-started-with-the-terminal/README.md). You can read all Markdown files directly on GitHub or in a local Markdown editor. No documentation build process is required.

To download a published copy of the course, use the repository's **Code → Download ZIP** option or copy its clone URL and run `git clone` with that actual URL. The [publishing guide](PUBLISHING.md) is for the person creating the GitHub repository.

## How to use the lessons

1. Read the objectives and prerequisites.
2. Create the lesson's sample files in its practice subdirectory.
3. Read a command and predict what it will do.
4. Execute it and inspect the result.
5. Try the exercises before opening their sample solutions.
6. Complete the chapter checklist, then continue through the navigation links.

Each lesson supplies its own sample data or explains what it needs. Some examples deliberately fail to teach error handling; the expected failure is stated in the surrounding text. Repeating a setup block can replace that lesson's named sample files. Use a new directory if you want to preserve a previous attempt.

Keep a small learning log with three fields: the command you used, what you expected, and what happened. This builds the habit of interpreting output instead of copying command sequences without context.

## Command conventions

| Convention | Meaning |
| --- | --- |
| A fenced `bash` block | Linux commands to run in Bash |
| A fenced `text` block | Example output or configuration; read it rather than execute it |
| A fenced `powershell` block | A Windows command, used only in WSL setup |
| No `$` or `#` prompt prefix | Command lines are ready to copy without removing a prompt |
| `# comment` inside a Bash block | Explanatory text ignored by the shell |
| `"$variable"` | A quoted variable expansion that preserves its value as one argument |
| `sudo` | An elevated operation subject to your account's authorization |
| `server.example.test`, `192.0.2.10` | Documentation placeholders, not live course servers |
| `UNIT`, `PID`, or `username` in prose | Values to replace as explained by the example |

When output varies by machine, the lesson describes the relevant fields instead of requiring an exact match. Username, UID, kernel release, device names, PIDs, timestamps, and network interfaces will often differ.

## Practice and administrator access

Use `$HOME/linux-basics-lab` for your practice files. Run those exercises as your ordinary account. Linux command-line deletion usually does not use a desktop recycle bin, so check paths before removing files.

Account changes, package transactions, and service operations are identified where they appear. Perform optional administrator labs in an environment you control and can recover. Read the starting-state checks and verify the result afterward. Rebooting, changing a remote access service, or modifying a network configuration can affect connectivity; the course begins with inspection and scoped local examples.

The [capstone helper](scripts/create-capstone-lab.sh) creates fictional input files and refuses an existing destination. The [log summary example](examples/summarize-log.sh) reads one file and prints counts. Both can be inspected before execution.

## Suggested learning paths

| Goal | Suggested sequence |
| --- | --- |
| First experience with Linux | Chapters 01 → 02 → 03, then continue in order |
| Everyday terminal productivity | Chapters 02 → 03 → 06 → 07 → 10 |
| Junior system administration | Complete the course, then repeat optional account and service exercises in a VM |
| Quick revision | Use the [quick reference](QUICK_REFERENCE.md), then return to the linked lesson for context |

## Frequently asked questions

### Do I need to memorize all the commands?

No. Learn how commands are structured, how to find help, and how to interpret their results. Use the quick reference and local manuals while practicing.

### Why does my command output differ from the example?

Your distribution, installed version, permissions, locale, hardware, and current system state can change output. Compare the meaning of the fields first. For deterministic text sorting in an exercise, the relevant lesson may use the `C` locale.

### Why is a command missing?

Minimal installations omit many tools. Use `command -v` to check availability and follow chapter 05 for the package family on your machine. A package name and its command name are not always identical.

### Should I add sudo when something fails?

First inspect the error. A wrong path, missing command, full filesystem, or incorrect argument is not fixed by administrator privileges. Chapter 10 provides a troubleshooting sequence.

### Does this replace a distribution's administration manual?

Use it as a practical foundation. Consult your distribution and application documentation for version-specific deployment, security policy, production maintenance, and recovery requirements.

## Sources and verification

The explanations and exercises are original. Official upstream and distribution manuals are linked in each lesson and collected in [SOURCES.md](SOURCES.md). Local manuals remain useful because they describe the installed version.

The initial repository was checked for relative links, Markdown structure, and Bash syntax, with representative file, text, script, archive, and restore exercises run in a Linux environment. Privileged account/package changes, interactive editors, and remote SSH access were not all exercised across every supported distribution. They are documented with their prerequisites and need validation in the learner's own lab.

**Begin the course:** [01 — Introduction to Linux](01-introduction-to-linux/README.md)
