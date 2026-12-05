# 02.1 The Shell, Commands, and Help

**Prerequisites:** A Linux terminal and an ordinary user account. The examples use Bash.

**Objectives:** Understand command structure, identify the command that will run, find documentation, and interpret an exit status.

## 1. Distinguish the terminal from the shell

A terminal application displays text and passes your input to a program. A shell interprets commands. Bash is one shell; others include Zsh and Fish. A desktop terminal and an SSH session can both run Bash.

Check that Bash is installed:

```bash
bash --version
```

If you normally use another shell, enter `bash` once before following this course. Run `exit` to leave that extra Bash session later. Within Bash, inspect its version:

```bash
printf '%s\n' "$BASH_VERSION"
```

The `SHELL` environment variable usually names your configured login shell. It does not reliably identify the shell currently interpreting a command.

The prompt might look like `learner@host:~$`. It is an invitation to type, not part of the command. This repository omits prompt characters so examples are easier to copy.

## 2. Read a command line

A common structure is:

```text
command [options] [arguments]
```

The brackets mean that a part is optional in this explanatory syntax. Do not type the brackets.

```bash
ls -lh /etc
```

Here, `ls` is the command, `-l` requests a detailed listing, `-h` uses readable size units, and `/etc` is the directory to inspect. Short options can often be combined, but the rules depend on the command. Use its help rather than assuming every program accepts the same options.

For many GNU commands, `--` ends option processing. This is useful when a filename begins with a hyphen. It is a convention supported by many tools, not a guarantee for every command.

## 3. Discover what will run

A command may be a shell builtin, an alias, a function, or an executable found through the `PATH` search list.

```bash
type cd
type ls
type -a ls
command -v bash
printf '%s\n' "$PATH"
```

`cd` is a builtin because changing directory must affect the shell itself. `type -a` shows multiple interpretations when available. `command -v` is useful for checking whether a command is available to the shell; its result is not always a filesystem path because a command may be a builtin or alias.

You may encounter `which ls` in other guides. `which` is often a separate program and may be absent or report shell definitions differently. Prefer Bash's `type` and `command -v` when investigating Bash command resolution.

## 4. Ask the right help system

| Situation | Command | What to expect |
| --- | --- | --- |
| Bash builtin | `help cd` | Help supplied by the running Bash. |
| External utility | `ls --help` | A compact option summary. |
| User command manual | `man 1 ls` | The manual's section 1 entry. |
| Configuration/file format | `man 5 passwd` | The password-file format, rather than the password-changing command. |
| Extended GNU documentation | `info coreutils` | A browsable manual, if installed. |
| Search manual descriptions | `apropos directory` | Related entries, if the manual index is available. |

In the usual `man` pager, press Space to move forward, `/` followed by a word to search, `n` for the next match, and `q` to quit. `info` also uses `q` to quit, but its navigation differs from `man`.

A minimal installation may not include `man`, `info`, or their documentation packages. Use `--help` and the official references below, then install documentation through your distribution's package manager when needed.

## 5. Use the keyboard efficiently

Tab completes many command and path names. The Up and Down arrows browse previous commands. `Ctrl+A` and `Ctrl+E` move to the beginning and end of a line in Bash's usual editing mode. `Ctrl+L` redraws the display.

`Ctrl+C` generally interrupts the foreground command. `Ctrl+D` sends end-of-input; at an empty shell prompt, it usually exits the shell. It is not an alternative to interrupting a command.

```bash
history 10
```

History helps repeat useful work, but it can retain what you type. Do not put passwords, access tokens, or private keys into example command lines.

## 6. Inspect success and failure

Commands return an integer status. Zero normally means success; a nonzero value has a command-specific meaning. Some tools use distinct nonzero values for normal negative results and actual errors.

```bash
true
printf 'Exit status: %s\n' "$?"
false
printf 'Exit status: %s\n' "$?"
```

The output is `0`, then `1`. Read `$?` immediately: another command replaces it. `false` is intentionally unsuccessful here; it does not damage anything.

## Common mistakes

- **Typing the prompt:** Enter `pwd`, not `$ pwd`.
- **Assuming no output means failure:** Many successful commands are silent. Check their documented behavior and exit status.
- **Using `sudo` to solve “command not found”:** First check spelling, command availability, and the correct package. Elevated privileges do not install a missing tool.
- **Confusing manual sections:** `man passwd` and `man 5 passwd` answer different questions.

## Practice

1. Identify whether `pwd` and `cd` are builtins in your current shell.
2. Find the location or shell interpretation of `bash`.
3. Open help for `cd`, and find how to return to your previous directory.
4. Run a successful command and print its status immediately.

<details>
<summary>Example solution</summary>

```bash
type pwd cd
command -v bash
help cd
true
printf 'Exit status: %s\n' "$?"
```

`cd -` changes to the previous working directory when one is recorded. Exact command paths and version strings vary by system.

</details>

## References

- [GNU Bash: shell builtin commands](https://www.gnu.org/software/bash/manual/html_node/Shell-Builtin-Commands.html)
- [GNU Bash: Bash builtins, including `help`, `history`, and `type`](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)

[Previous: Chapter introduction](README.md) | [Chapter index](README.md) | [Next: Paths, Quoting, and Expansion](02-paths-and-expansion.md)
