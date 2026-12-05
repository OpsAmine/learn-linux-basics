# 02.3 Redirection and Pipelines

**Prerequisites:** [Paths and quoting](03-paths-and-expansion.md). The examples use Bash without `sudo`.

**Objectives:** Redirect input and output, separate error messages, combine tools, and understand pipeline exit status.

## 1. Prepare sample data

This setup replaces the named example log if it already exists.

```bash
stream_lab="$HOME/linux-basics-lab/streams"
mkdir -p -- "$stream_lab"
printf 'info ready\nwarning disk\ninfo done\n' > "$stream_lab/events.log"
```

Each line ends with a newline. The sample contains three lines, including two beginning with `info `.

## 2. Understand the standard streams

Programs commonly use three standard file descriptors:

| Descriptor | Name | Usual purpose |
| --- | --- | --- |
| `0` | Standard input, or stdin | Input data, often from the keyboard. |
| `1` | Standard output, or stdout | Normal results. |
| `2` | Standard error, or stderr | Diagnostics and error messages. |

By default, stdout and stderr usually appear in the same terminal. They remain separate streams that you can redirect independently.

```bash
wc -l < "$stream_lab/events.log"
```

`<` makes the file the command's standard input. The result is `3`. Because `wc` received its input through stdin, it does not append an input filename to that result.

## 3. Create and append output files

```bash
printf 'First entry\n' > "$stream_lab/report.txt"
printf 'Second entry\n' >> "$stream_lab/report.txt"
cat -- "$stream_lab/report.txt"
```

`>` creates a file or replaces its existing contents. `>>` creates a file or appends to it. The output now contains both entries.

The shell opens a redirection destination before running the command. Writing a command's output back to its own input file can therefore destroy the input before it is read. For example, `sort file > file` is incorrect. Use a different destination and inspect it before replacing the original.

Redirect only errors with `2>`:

```bash
cat -- "$stream_lab/missing-example.txt" 2> "$stream_lab/errors.log"
cat -- "$stream_lab/errors.log"
```

The first command deliberately fails because the named sample does not exist. Its diagnostic is saved; its nonzero exit status is still a failure status. Use `2>>` to append diagnostics instead.

## 4. Combine streams in the correct order

```bash
ls -- "$stream_lab/events.log" "$stream_lab/missing-example.txt" > "$stream_lab/combined.log" 2>&1
cat -- "$stream_lab/combined.log"
```

This intentionally produces a normal result and an error. First, stdout goes to `combined.log`; then `2>&1` makes stderr use stdout's current destination.

Order matters. In `command 2>&1 > file`, stderr first adopts the original stdout destination, usually the terminal, and stdout then moves to the file. That does not capture both streams in the file.

`/dev/null` discards what is written to it. Use it when deliberately ignoring output; suppressing every diagnostic while learning makes problems harder to understand.

## 5. Connect tools through a pipeline

```bash
grep '^info ' "$stream_lab/events.log" | wc -l
```

`grep` selects the two matching lines. `|` passes its stdout to `wc`, which counts them. A normal pipe does not include stderr.

Save a result while also displaying it with `tee`:

```bash
printf 'pear\napple\npear\n' | sort | uniq -c | tee "$stream_lab/counts.txt"
```

The pipeline sorts the names, counts adjacent equal lines, then sends the result both to the terminal and to `counts.txt`. `tee` replaces an existing destination by default; `tee -a` appends.

You will study `grep`, `sort`, and `uniq` in [Data Processing](../07-data-processing/README.md). Here, focus on how data moves between them.

## 6. Check the whole pipeline

By default, Bash reports the last command's status as the pipeline status:

```bash
false | true
printf 'Pipeline status: %s\n' "$?"
```

This prints `0`, despite the first command returning `1`. Bash's `pipefail` option reports the rightmost nonzero status when any pipeline command fails. Use a subshell to demonstrate it without changing your current shell's settings:

```bash
(
    set -o pipefail
    false | true
    printf 'Pipeline status with pipefail: %s\n' "$?"
)
```

This prints `1`. `pipefail` is useful, but a nonzero status still needs interpretation: `grep` returns `1` for no match, and early-closing consumers can cause upstream pipe errors.

To inspect each component in Bash, expand `PIPESTATUS` immediately after the pipeline:

```bash
false | true
printf 'Component status: %s\n' "${PIPESTATUS[@]}"
```

This prints `1` and `0`. Another command would replace that array.

For sequential work, `&&` runs the next command only if the previous command succeeded. `||` runs the next command only if the previous command returned a nonzero status. For example:

```bash
mkdir -p -- "$stream_lab/checks" && printf 'Directory is ready\n'
```

This prints the message only when directory creation succeeds. Unlike `|`, these operators control execution; they do not pass output as input.

## Common mistakes

- **Expecting errors to enter a normal pipe:** `|` connects stdout. Redirect stderr explicitly only when that is the intended data flow.
- **Assuming `sudo` applies to shell redirection:** The current shell opens `> file`. Elevating the preceding program does not elevate that redirection.
- **Appending when a fresh report is required:** Choose `>` or `>>` based on the intended result.
- **Treating any zero pipeline status as proof of complete success:** Check relevant components or use `pipefail` with an understanding of the tools.

## Practice

1. Save only the `info` lines to a new file.
2. Count the saved lines using input redirection.
3. Append one more information line, then verify the new count.
4. Display that file and save a second copy through `tee`.

<details>
<summary>Example solution</summary>

```bash
grep '^info ' "$stream_lab/events.log" > "$stream_lab/info.log"
wc -l < "$stream_lab/info.log"
printf 'info verified\n' >> "$stream_lab/info.log"
wc -l < "$stream_lab/info.log"
cat -- "$stream_lab/info.log" | tee "$stream_lab/info-copy.log"
```

The counts are `2`, then `3`. `tee "$stream_lab/info-copy.log" < "$stream_lab/info.log"` would also work without an extra `cat` process.

</details>

## References

- [GNU Bash: redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
- [GNU Bash: pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)
- [GNU Bash: variables, including `PIPESTATUS`](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html)
- [GNU Coreutils: `tee`](https://www.gnu.org/software/coreutils/manual/html_node/tee-invocation.html)
