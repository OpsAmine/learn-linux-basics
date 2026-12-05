# Files and Directories

**Prerequisites:** Bash, an ordinary account, and [paths and quoting](../02-getting-started-with-the-terminal/02-paths-and-expansion.md).

**Objectives:** Inspect files, create a directory tree, copy and move data, and remove only the intended practice files.

## 1. Prepare a workspace

Use a dedicated directory so your practice files remain separate from personal documents. The following setup replaces the named `report.txt` sample if it already exists.

```bash
file_lab="$HOME/linux-basics-lab/files"
mkdir -p -- "$file_lab/documents" "$file_lab/backups"
printf 'Linux practice report\nStatus: draft\n' > "$file_lab/documents/report.txt"
touch -- "$file_lab/empty.txt"
```

`mkdir` creates directories. `-p` creates missing parents and accepts directories that already exist. `touch` creates an empty file when the path is absent; when the file exists, it normally updates timestamps without erasing its contents.

Do not confuse `touch existing.txt` with `> existing.txt`: the latter truncates the existing file.

## 2. Inspect before changing

```bash
ls -lah -- "$file_lab"
ls -ld -- "$file_lab/documents"
file -- "$file_lab/documents/report.txt"
stat -- "$file_lab/documents/report.txt"
```

`ls -l` shows a detailed listing, `-a` includes hidden names, and `-h` formats sizes for reading. `ls -ld` describes the directory itself instead of listing its contents. `file` identifies likely content type; a filename extension alone does not determine a Linux file's contents or whether it is executable.

`stat` provides metadata such as size, access mode, owner, and timestamps. Modification time tracks content changes. Change time tracks inode metadata changes, including some permission and ownership changes; it is not a general creation time. A birth/creation timestamp is available only when supported by the filesystem and tools.

Some minimal systems do not install `file` by default. Check `command -v file` and use the [package management chapter](../05-package-management/README.md) if it is missing.

## 3. Copy a file

```bash
cp -i -- "$file_lab/documents/report.txt" "$file_lab/backups/report-copy.txt"
cat -- "$file_lab/backups/report-copy.txt"
```

The first operand is the source, and the second is the destination. `-i` asks before overwriting an existing destination. Answer only after checking the displayed filename. A copy is separate from its source; editing one does not update the other.

Destination type changes the result:

```bash
cp -i -- "$file_lab/documents/report.txt" "$file_lab/backups/"
```

Because `backups/` is a directory, this creates or replaces `backups/report.txt`. An explicit trailing slash helps communicate that the destination should be a directory.

To copy a directory's contents, first create the destination:

```bash
mkdir -p -- "$file_lab/documents-copy"
cp -a -- "$file_lab/documents/." "$file_lab/documents-copy/"
```

GNU `cp -a` recursively copies while attempting to preserve attributes and symbolic links. What it can preserve depends on your privileges and the destination filesystem. The `/.` means the contents of the source directory, including hidden entries. `cp -r` is the simpler recursive option when full attribute preservation is unnecessary.

Copying into an existing directory merges entries; it does not remove unrelated destination files. A successful copy is therefore not proof that two complete directory trees match.

## 4. Move or rename

```bash
mv -i -- "$file_lab/backups/report-copy.txt" "$file_lab/backups/report-reviewed.txt"
ls -l -- "$file_lab/backups"
```

`mv` renames a path or moves it into another directory. On the same filesystem, a normal rename does not copy all file contents. Across filesystems, a move generally requires copying and then removing the original, so it can take longer and fail partway through.

If you repeat the example, the old source name may no longer exist. Inspect the directory instead of repeatedly retrying the same command.

## 5. Remove files deliberately

`rm` removes directory entries. It does not normally send files to the desktop trash, and recovery is not guaranteed.

The following removes only the empty sample created in this lesson:

```bash
ls -l -- "$file_lab/empty.txt"
rm -i -- "$file_lab/empty.txt"
```

Answer `y` only if the prompt names that sample. `rmdir` removes an empty directory and refuses one containing files:

```bash
mkdir -p -- "$file_lab/empty-directory"
rmdir -- "$file_lab/empty-directory"
```

For recursive removal, practice only on this disposable tree:

```bash
mkdir -p -- "$file_lab/disposable"
printf 'Disposable sample\n' > "$file_lab/disposable/sample.txt"
find "$file_lab/disposable" -print
rm -ri -- "$file_lab/disposable"
```

`-r` includes directory contents, and `-i` asks interactively. Review each prompt. Do not generalize this example to `/`, your entire home directory, or an unfamiliar variable. Avoid recursive deletion with force while learning.

## Common mistakes

- **Reversing source and destination:** Read a copy or move command from left to right before pressing Enter.
- **Assuming `touch` empties files:** Use intentional redirection only when replacing content is the goal.
- **Copying a directory twice and creating unexpected nesting:** Inspect the existing destination and understand whether you are copying a directory or its contents.
- **Expecting `rmdir` to remove a populated tree:** Its refusal protects you from deleting contents unintentionally.
- **Using file permissions to predict deletion alone:** Deletion also depends on the parent directory; the next permissions lesson explains why.

## Practice

1. Create a `practice` directory inside this lesson's workspace.
2. Create `notes.txt` with two lines of text.
3. Copy it to `notes-backup.txt`, then rename that copy to `notes-reviewed.txt`.
4. Inspect both files before removing only the renamed copy.

<details>
<summary>Example solution</summary>

```bash
mkdir -p -- "$file_lab/practice"
printf 'Line one\nLine two\n' > "$file_lab/practice/notes.txt"
cp -i -- "$file_lab/practice/notes.txt" "$file_lab/practice/notes-backup.txt"
mv -i -- "$file_lab/practice/notes-backup.txt" "$file_lab/practice/notes-reviewed.txt"
ls -l -- "$file_lab/practice"
cat -- "$file_lab/practice/notes-reviewed.txt"
rm -i -- "$file_lab/practice/notes-reviewed.txt"
```

The original `notes.txt` remains after you approve removal of the reviewed copy.

</details>

## References

- [GNU Coreutils: copying files with `cp`](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html)
- [GNU Coreutils: moving files with `mv`](https://www.gnu.org/software/coreutils/manual/html_node/mv-invocation.html)
- [GNU Coreutils: removing files with `rm`](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html)
- [GNU Coreutils: `touch`](https://www.gnu.org/software/coreutils/manual/html_node/touch-invocation.html)
- [GNU Coreutils: `stat`](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html)
