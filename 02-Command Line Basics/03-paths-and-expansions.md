# Paths, Quoting, and Expansion

**Prerequisites:** [The shell and help](02-shell-and-help.md). Use Bash and an ordinary account.

**Objectives:** Navigate the filesystem, handle spaces correctly, and distinguish variables, wildcard patterns, and literal text.

## 1. Prepare sample files

This setup creates a dedicated practice directory. It replaces only the three named sample text files if they already exist.

```bash
path_lab="$HOME/linux-basics-lab/paths"
mkdir -p -- "$path_lab/reports"
printf 'First note\n' > "$path_lab/note-1.txt"
printf 'Second note\n' > "$path_lab/note-2.txt"
printf 'Monthly report\n' > "$path_lab/reports/monthly report.txt"
```

A variable assignment has no spaces around `=`. Double quotes keep the expanded value together as a single argument.

## 2. Understand absolute and relative paths

An **absolute path** starts at `/`, the filesystem root. A **relative path** starts from your current working directory. Linux paths use `/` as the separator, and names are normally case-sensitive.

```bash
pwd
cd -- "$path_lab"
pwd
ls -la
ls -- reports
ls -- "$path_lab/reports"
```

The last two commands inspect the same directory after the `cd` succeeds. The absolute path still works after you move elsewhere.

| Path | Meaning |
| --- | --- |
| `/` | Root of the filesystem hierarchy. |
| `.` | Current directory. |
| `..` | Parent directory. |
| `~` | Bash expansion for your home directory when unquoted in the appropriate position. |
| `$HOME` | The value of your home-directory environment variable. |
| `-` with `cd` | The previous working directory, if recorded. |

```bash
cd -- "$path_lab/reports"
cd ..
cd -
cd
```

The first command enters `reports`; `cd ..` returns to its parent; `cd -` returns to `reports`; and plain `cd` returns home. `cd -` normally prints the directory it enters.

Names beginning with `.` are hidden by the normal `ls` display. `ls -a` includes them, along with `.` and `..`; `ls -A` includes hidden names without those two special entries.

## 3. Quote text intentionally

Spaces separate arguments unless quoting prevents it. Single quotes preserve literal text. Double quotes preserve spaces while still allowing variable and command substitution.

```bash
course_topic='Linux basics'
printf '%s\n' "$course_topic"
printf '%s\n' '$course_topic'
cat -- "$path_lab/reports/monthly report.txt"
```

The first `printf` prints `Linux basics`; the second prints the literal characters `$course_topic`. The `cat` command receives one path even though the filename contains a space.

Do not write `"~/linux-basics-lab"` when you intend home-directory expansion: quoted `~` is literal. Prefer `"$HOME/linux-basics-lab"`.

A useful default is to quote variables: `"$file"`, `"$directory"`, and `"$user_text"`. Unquoted values can undergo word splitting and filename expansion. This can turn one intended argument into several unrelated arguments.

## 4. Match filenames with patterns

Bash expands wildcard patterns before most commands receive their arguments.

| Pattern | Meaning |
| --- | --- |
| `*` | Zero or more characters within a path component. |
| `?` | One character. |
| `[12]` | One character from the listed set. |

```bash
printf '%s\n' "$path_lab"/*.txt
printf '%s\n' "$path_lab"/note-?.txt
printf '%s\n' "$path_lab"/note-[12].txt
```

The directory variable is quoted; the wildcard is outside the quotes so Bash can expand it. The first command lists the two sample text paths, not text files inside `reports`. A normal `*` pattern does not descend into subdirectories and normally excludes names beginning with `.`.

With Bash's default settings, an unmatched pattern is passed through unchanged. `printf '%s\n' "$path_lab"/*.csv` may therefore print a literal `*.csv` path. Do not assume that an unmatched pattern always becomes an empty list.

## 5. Recognize other expansions

Brace expansion produces text combinations; it does not search the filesystem:

```bash
printf '%s\n' lesson-{01..03}
```

Command substitution captures a command's standard output, removing trailing newline characters:

```bash
today=$(date +%F)
printf 'Report date: %s\n' "$today"
```

Arithmetic expansion evaluates integer arithmetic:

```bash
printf 'Total: %s\n' "$((3 + 4))"
```

You do not need every Bash expansion immediately. Learn to identify which parts Bash processes before the destination command sees them. This explains why a search pattern often needs quotes and why paths containing spaces need careful handling.

## Common mistakes

- **Using a Windows-style path:** Inside Linux, use the path supplied by your Linux environment; drive-letter paths are not ordinary Linux absolute paths.
- **Assuming `cd /` means your home:** `/` is the hierarchy root. Use `cd` or `cd "$HOME"` for home.
- **Quoting an entire wildcard pattern:** `"$path_lab/*.txt"` contains a literal `*`; `"$path_lab"/*.txt` permits expansion.
- **Using an expansion before checking it:** Print unfamiliar patterns with `printf '%s\n'` before using them with commands that change files.

## Practice

1. Print the absolute path of your practice directory.
2. Display the report whose name contains a space.
3. List the two top-level `.txt` paths without entering the directory.
4. Print both the value of `HOME` and the literal text `$HOME`.

<details>
<summary>Example solution</summary>

```bash
printf '%s\n' "$path_lab"
cat -- "$path_lab/reports/monthly report.txt"
printf '%s\n' "$path_lab"/*.txt
printf '%s\n' "$HOME"
printf '%s\n' '$HOME'
```

These solutions rely on the `path_lab` variable from the setup. If you opened a new terminal, assign it again before using the examples.

</details>

## References

- [GNU Bash: quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)
- [GNU Bash: double quotes](https://www.gnu.org/software/bash/manual/html_node/Double-Quotes.html)
- [GNU Bash: shell expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html)
- [GNU Bash: filename expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)

[Previous: The Shell, Commands, and Help](01-shell-and-help.md) | [Chapter index](README.md) | [Next: Redirection and Pipelines](03-redirection-and-pipelines.md)
