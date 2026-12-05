# Search, Links, and Archives

**Prerequisites:** [File operations](01-files-and-directories.md), quoted paths, and output redirection. Use Bash and GNU tools as an ordinary user.

**Objectives:** Find paths by criteria, distinguish hard and symbolic links, and restore a verified archive into a separate directory.

## 1. Prepare sample files

This setup replaces the named sample text files if they already exist. Perform the link exercise once; repeated `ln` commands should refuse existing link names.

```bash
search_lab="$HOME/linux-basics-lab/search-archives"
mkdir -p -- "$search_lab/docs" "$search_lab/logs"
printf 'Remember to verify backups.\n' > "$search_lab/docs/notes.txt"
printf 'Practice application started.\n' > "$search_lab/logs/application.log"
printf 'Shared file contents\n' > "$search_lab/original.txt"
```

## 2. Search for paths with `find`

`find` walks a directory tree and evaluates tests for each entry.

```bash
find "$search_lab" -type f -name '*.log' -print
find "$search_lab" -maxdepth 1 -type d -print
find "$search_lab" -type f -iname '*.TXT' -print
```

`-type f` selects regular files; `-type d` selects directories. `-name` matches a base filename, and GNU `-iname` ignores case. `-maxdepth 1` restricts traversal to the starting directory and its immediate children.

Keep the pattern quoted. With `-name '*.log'`, `find` receives the wildcard and matches it while traversing. Without quotes, Bash may expand the pattern against your current directory before `find` runs.

You can combine criteria:

```bash
find "$search_lab" -type f -mtime -7 -print
find "$search_lab" -type f -size +1M -print
```

The first example finds files modified less than seven 24-hour periods ago. The second selects files larger than one mebibyte using GNU `find` size units. The tiny practice files will not match that size test.

Pass matching paths directly to another command with `-exec`:

```bash
find "$search_lab" -type f -name '*.txt' -exec wc -l -- {} +
```

`{}` stands for the matching paths, and `+` groups them into as few invocations as practical. Paths containing spaces remain distinct arguments. This is preferable to splitting `find` output on whitespace. Preview selections with `-print` before adapting any search to change or delete files.

## 3. Understand links

A hard link is another name for the same underlying file. On a normal Linux filesystem, hard links to regular files share an inode, cannot cross filesystem boundaries, and do not depend on one particular filename remaining present.

A symbolic link is a separate object containing a target path. It can point to another filesystem or to a directory. It becomes broken when that target path no longer resolves.

```bash
ln -- "$search_lab/original.txt" "$search_lab/hard-link.txt"
ln -s -- original.txt "$search_lab/soft-link.txt"
ls -li -- "$search_lab/original.txt" "$search_lab/hard-link.txt" "$search_lab/soft-link.txt"
readlink -- "$search_lab/soft-link.txt"
```

The original and hard link have the same inode number. The symbolic link shows a target of `original.txt`. A relative symbolic-link target is interpreted relative to the directory containing the link, not your current working directory.

Observe what happens when the original name changes:

```bash
mv -i -- "$search_lab/original.txt" "$search_lab/renamed.txt"
cat -- "$search_lab/hard-link.txt"
ls -l -- "$search_lab/soft-link.txt"
```

The hard link still reads the contents. The symbolic link still points to the now-missing `original.txt`. Its own entry continues to exist even though opening its target would fail.

## 4. Create and inspect an archive

An archive packages multiple paths together. Compression reduces its encoded size. A `.tar.gz` combines a tar archive with gzip compression.

```bash
tar -czf "$search_lab/docs.tar.gz" -C "$search_lab" docs
tar -tzf "$search_lab/docs.tar.gz"
```

| Option | Meaning |
| --- | --- |
| `-c` | Create an archive. |
| `-t` | List archive members. |
| `-x` | Extract archive members. |
| `-z` | Use gzip compression. |
| `-f` | Use the following archive filename. |
| `-C` | Change to the following directory for subsequent operands or extraction. |

Using `-C` allows the archive to contain `docs/notes.txt` instead of a full home-directory path. The archive is written outside `docs`, so it does not include itself.

Inspect an unfamiliar archive before extracting it. Extract without `sudo`, into a dedicated directory, and avoid options that override path protections.

## 5. Restore and compare

Create a new empty restore directory each time:

```bash
restore_dir=$(mktemp -d "$search_lab/restore.XXXXXX") &&
    tar -xzf "$search_lab/docs.tar.gz" -C "$restore_dir" &&
    diff -r -- "$search_lab/docs" "$restore_dir/docs"
```

`mktemp -d` replaces the `X` characters with a unique suffix and creates the directory. `&&` proceeds only after the previous command succeeds, so a failed directory creation does not trigger extraction. `diff -r` compares the two trees' contents; no output with status `0` indicates no differences found. This simple comparison does not audit every filesystem attribute.

Creating an archive is only half the task. A restore check demonstrates that the expected files can actually be read back. Keeping the archive on the same disk remains practice, not protection against that disk failing.

## 6. Recognize gzip and ZIP commands

To compress one file while retaining the original, use gzip's stdout option:

```bash
gzip -c -- "$search_lab/docs/notes.txt" > "$search_lab/notes.txt.gz"
gzip -dc -- "$search_lab/notes.txt.gz"
```

`-c` writes to stdout; `-d` decompresses. Without `-c` or a keep option, normal gzip file processing can replace the input file with its compressed counterpart.

When sharing ZIP archives, `zip` and `unzip` are optional packages. From the practice directory, `zip -r docs.zip docs` creates an archive, `unzip -l docs.zip` lists it, and `unzip docs.zip -d restored-zip` extracts it. Use an empty destination and inspect the archive first.

## Common mistakes

- **Searching the entire system immediately:** Start with the directory relevant to the task; `/` is slower and introduces unrelated permission errors.
- **Treating a symbolic link as a second independent copy:** It refers to a path; it does not back up the target data.
- **Putting the archive inside the directory being archived:** This can include a changing archive in its own input.
- **Assuming extraction succeeded because a file exists:** List the archive, check extraction status, and compare restored data.

## Practice

1. Find all sample `.txt` regular files under `docs`.
2. Count their lines with `find -exec`.
3. Create a separate archive of `logs`.
4. List that archive and restore it into a new empty directory.

<details>
<summary>Example solution</summary>

```bash
find "$search_lab/docs" -type f -name '*.txt' -print
find "$search_lab/docs" -type f -name '*.txt' -exec wc -l -- {} +
tar -czf "$search_lab/logs.tar.gz" -C "$search_lab" logs
tar -tzf "$search_lab/logs.tar.gz"
logs_restore=$(mktemp -d "$search_lab/logs-restore.XXXXXX") &&
    tar -xzf "$search_lab/logs.tar.gz" -C "$logs_restore" &&
    diff -r -- "$search_lab/logs" "$logs_restore/logs"
```

Stop if directory creation fails. A successful final comparison prints no differences.

</details>

## References

- [GNU Findutils: filename patterns](https://www.gnu.org/software/findutils/manual/html_node/find_html/Base-Name-Patterns.html)
- [GNU Findutils: running commands on multiple files](https://www.gnu.org/software/findutils/manual/html_node/find_html/Multiple-Files.html)
- [GNU Coreutils: `ln`](https://www.gnu.org/software/coreutils/manual/html_node/ln-invocation.html)
- [GNU tar manual](https://www.gnu.org/software/tar/manual/tar.html)
- [GNU gzip manual](https://www.gnu.org/software/gzip/manual/gzip.html)
