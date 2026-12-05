# 📖 Transforming and Summarizing Text

## Objectives and prerequisites

You will extract fields, count repeated values, replace text, and calculate a simple total. Complete [Viewing and searching text](01-viewing-and-searching-text.md) first. The examples use normal-user files and do not require administrator access.

A useful habit is to build a pipeline one command at a time. Inspect each stage before adding another pipe. A pipeline can complete successfully and still produce the wrong answer if you misunderstand the input format.

## 1. Create a predictable dataset

This setup creates or replaces the exercise file:

```bash
mkdir -p "$HOME/linux-basics-lab/data"
cd "$HOME/linux-basics-lab/data" || exit
cat > inventory.csv <<'EOF'
host,team,memory_gib
web-01,platform,8
db-01,data,32
web-02,platform,16
backup-01,storage,8
db-02,data,16
EOF
```

The dataset has a header and five records. Each record has exactly three comma-separated fields. It deliberately contains no quoted commas, embedded newlines, or escaped quotes. `cut -d,` and `awk -F,` are suitable for this restricted format; they are **not general CSV parsers**. Use a CSV-aware tool, such as Python's `csv` module, for real CSV that permits these features.

## 2. Extract fields with `cut`

```bash
cut -d, -f1 inventory.csv
cut -d, -f1,3 inventory.csv
```

`-d,` sets the delimiter to a comma. `-f1` selects the first field, and `-f1,3` selects the first and third. Field numbering starts at `1`. The header is included because `cut` has no special knowledge of column headings.

To skip the header:

```bash
tail -n +2 inventory.csv | cut -d, -f2
```

The `+2` means start at line two, rather than print the last two lines. The output is a list of team names.

## 3. Sort values and count repetitions

```bash
tail -n +2 inventory.csv | cut -d, -f2 | LC_ALL=C sort | uniq -c
```

This produces counts equivalent to:

```text
2 data
2 platform
1 storage
```

The actual output pads the counts with spaces. `uniq` groups **adjacent** equal lines; sorting first brings identical teams together. `LC_ALL=C` applies a predictable byte-based ordering to this `sort` command. It is useful in reproducible examples; it does not provide language-aware sorting for every human language.

To obtain only distinct names, use `sort -u`:

```bash
tail -n +2 inventory.csv | cut -d, -f2 | LC_ALL=C sort -u
```

Sort the original records by memory size:

```bash
tail -n +2 inventory.csv | LC_ALL=C sort -t, -k3,3n -k1,1
```

`-t,` selects the separator; `-k3,3n` uses only field three as a numeric key. `-k1,1` breaks ties using the hostname. Without numeric comparison, text such as `16` can appear before `8` because text is compared character by character.

## 4. Translate characters with `tr`

`tr` reads standard input; it does not accept an input filename in the same way as `grep`.

```bash
printf '%s\n' 'linux basics' | tr '[:lower:]' '[:upper:]'
printf '%s\n' 'one     two   three' | tr -s ' '
```

The first example prints `LINUX BASICS`. The second squeezes consecutive spaces into one. Character classes are clearer than assuming every alphabet is an ASCII range. Keep locale and encoding in mind when processing non-ASCII text.

## 5. Preview replacements with `sed`

```bash
sed 's/platform/operations/g' inventory.csv
```

The substitution has four components: `s`, the pattern, its replacement, and the optional `g` flag. `g` replaces every match in each line instead of only the first. `sed` prints the transformed text and leaves the source unchanged here.

Save the result under a different name:

```bash
sed 's/platform/operations/g' inventory.csv > inventory-updated.csv
diff -u inventory.csv inventory-updated.csv
```

`diff` returns status `1` when files differ; that is expected here. Never redirect a command's output to the same file it is reading: the shell can truncate the file before the command opens it. Learn preview-and-review before using an editor's in-place options.

## 6. Work with fields and totals using `awk`

An `awk` program consists of patterns and actions. Each input record is split into fields; `$1` is field one, and `$0` is the complete record.

```bash
awk -F, 'NR > 1 {print $1, $3}' inventory.csv
awk -F, 'NR > 1 && $3 >= 16 {print $1, $3}' inventory.csv
awk -F, 'NR > 1 {total += $3} END {print "Total GiB:", total}' inventory.csv
```

`-F,` sets the field separator. `NR` is the record number, so `NR > 1` skips the header. The second command keeps only machines with at least `16` GiB. The last accumulates field three and prints `Total GiB: 80` after all records are processed.

Single quotes protect the program from Bash. Without them, Bash might expand `$1` and `$3` before `awk` sees them. The examples use common `awk` syntax and do not require GNU-specific extensions.

## Common mistakes

| Mistake | Correction |
| --- | --- |
| Running `uniq` on unsorted repeated values | Sort first when the task is to count all identical lines. |
| Sorting sizes as plain text | Select a numeric key with `-n` or `-k...n`. |
| Including the header in calculations | Skip it explicitly. |
| Editing the input through `> input.csv` | Write a different output file, inspect it, and then decide whether to replace the original. |
| Splitting arbitrary CSV on every comma | Use a parser that understands CSV quoting. |

## Practice

1. List the unique team names.
2. Print only hosts assigned to `data`.
3. Calculate the memory total for the `platform` team.
4. Save a copy in which `storage` becomes `backup`, while preserving the source.

<details>
<summary>Sample solution</summary>

```bash
tail -n +2 inventory.csv | cut -d, -f2 | LC_ALL=C sort -u
awk -F, 'NR > 1 && $2 == "data" {print $1}' inventory.csv
awk -F, 'NR > 1 && $2 == "platform" {total += $3} END {print total}' inventory.csv
sed 's/storage/backup/g' inventory.csv > inventory-backup-team.csv
```

The `data` hosts are `db-01` and `db-02`; the `platform` total is `24` GiB. The original `inventory.csv` still contains `storage`.

</details>

## References

- GNU Coreutils: [cut](https://www.gnu.org/software/coreutils/manual/html_node/cut-invocation.html), [sort](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html), [uniq](https://www.gnu.org/software/coreutils/manual/html_node/uniq-invocation.html), and [tr](https://www.gnu.org/software/coreutils/manual/html_node/tr-invocation.html).
- [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html).
- [GNU Awk user's guide](https://www.gnu.org/software/gawk/manual/html_node/index.html).
- [Python standard library: csv](https://docs.python.org/3/library/csv.html) — an example of format-aware parsing.
