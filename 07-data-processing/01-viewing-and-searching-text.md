# Viewing and Searching Text

## Objectives and prerequisites

You will inspect text files, find relevant records, and distinguish a successful search from an error. You need basic paths and redirection from [Chapter 02](../02-getting-started-with-the-terminal/README.md). All exercises run as your normal user.

## 1. Create a small practice log

The following setup creates or replaces only the named exercise file. The quoted `EOF` prevents Bash from expanding the contents of the here-document.

```bash
mkdir -p "$HOME/linux-basics-lab/data"
cd "$HOME/linux-basics-lab/data" || exit
cat > events.log <<'EOF'
09:00 INFO web started
09:01 WARN disk usage=72%
09:02 ERROR api request timeout
09:03 INFO api retry succeeded
09:04 ERROR web upstream unavailable
09:05 INFO worker finished
EOF
```

This is invented training data. Real application logs may have different fields or contain sensitive information.

## 2. Choose the right viewer

```bash
cat events.log
head -n 3 events.log
tail -n 2 events.log
wc -l events.log
```

`cat` prints the entire file. `head` selects the beginning; `tail` selects the end. `wc -l` counts newline characters, so the result is `6` for this file. A final text fragment without a terminating newline would not add another newline to that count.

For a long file, use a pager:

```bash
less events.log
```

Inside `less`, press **Space** for the next page, **b** for the previous page, **/ERROR** then **Enter** to search, **n** for the next match, and **q** to quit. These are keys entered inside the viewer, not shell commands. Minimal installations may require the `less` package.

To watch new lines arrive:

```bash
tail -f events.log
```

Leave it running and append a line from a second terminal if desired. Press **Ctrl+C** to stop watching. Nothing new appears if nothing is appended. For an application that renames and recreates logs during rotation, GNU `tail -F` follows the filename and retries; `-f` normally follows the already-open file descriptor.

Use viewers on known text files. Printing an unknown binary file can make a terminal difficult to read; inspect it with `file filename` first.

## 3. Search with `grep`

```bash
grep 'ERROR' events.log
grep -n 'ERROR' events.log
grep -i 'error' events.log
grep -v ' INFO ' events.log
grep -c 'ERROR' events.log
```

The options add line numbers (`-n`), ignore case (`-i`), invert the selection (`-v`), or count matching **lines** (`-c`). The original file is unchanged. The numbered search produces:

```text
3:09:02 ERROR api request timeout
5:09:04 ERROR web upstream unavailable
```

Quote patterns so Bash passes them to `grep` intact. Without quotes, spaces can create extra arguments and wildcard characters can expand to filenames before `grep` runs.

## 4. Literal text and regular expressions

By default, `grep` interprets a regular expression. In a regular expression, `.` means any single character, `^` anchors the beginning of a line, and `$` anchors its end. These rules differ from shell filename wildcards.

```bash
grep -F 'usage=72%' events.log
grep '^09:0[24]' events.log
grep -E ' (WARN|ERROR) ' events.log
```

`-F` treats the pattern as fixed text. Choose it for a literal value that may contain characters such as `.` or `[`. `-E` enables extended regular expressions; the final example uses alternatives to select warning or error records. The surrounding spaces prevent matching the same letters inside a longer word.

To search a directory of your own text files:

```bash
grep -r -n --include='*.log' 'ERROR' .
```

`-r` searches recursively, and the quoted include pattern selects log filenames. Start in the intended directory instead of searching the whole operating system.

Optional alternative, if `ripgrep` is installed:

```bash
rg -n 'ERROR' .
```

`rg` is convenient for project trees, but its default filtering, including ignored and hidden files, differs from `grep -r`. Do not assume the two commands always inspect the same files.

## 5. Understand search exit statuses

GNU `grep` normally returns `0` when it selects a line, `1` when it finds no matching lines, and `2` for an error. Capture `$?` immediately:

```bash
grep 'NEVER_PRESENT' events.log
search_status=$?
printf 'Search exit status: %s\n' "$search_status"
```

The result is `1`; the command still performed its search correctly. Other `grep` implementations may use other values above `1` for errors. With `grep -q`, a match can produce success even if another input also has an error, so use ordinary output when diagnosing access problems.

## Common mistakes

| Mistake | Correction |
| --- | --- |
| Dumping a huge file with `cat` | Open it in `less` or select a few lines with `head`/`tail`. |
| Treating `grep -c` as a count of every occurrence | It counts selected lines, even if a line contains several matches. |
| Interpreting no matches as a broken tool | Check the exit status and spelling of the pattern. |
| Expecting `tail -f` to exit by itself | Stop the live view with Ctrl+C. |

## Practice

1. Show the first two records.
2. Find every line containing the literal word `api`, with line numbers.
3. Count the records whose severity is `INFO`.
4. Save warning and error records to `attention.log`, then inspect it.

<details>
<summary>Sample solution</summary>

```bash
head -n 2 events.log
grep -n -w -F 'api' events.log
grep -c ' INFO ' events.log
grep -E ' (WARN|ERROR) ' events.log > attention.log
cat attention.log
```

The `INFO` count is `3`, and `attention.log` has `3` records. These results assume the original six-line fixture has not been extended.

</details>

## References

- [GNU Grep manual](https://www.gnu.org/software/grep/manual/grep.html) — patterns, options, and exit statuses.
- [GNU Coreutils: head](https://www.gnu.org/software/coreutils/manual/html_node/head-invocation.html), [tail](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html), and [wc](https://www.gnu.org/software/coreutils/manual/html_node/wc-invocation.html).
- [less project manual](https://greenwoodsoftware.com/less/less.man.html).
- [ripgrep user guide](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md).

