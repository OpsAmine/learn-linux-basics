# Editing with nano

## Objectives and prerequisites

Open a text file, make a controlled change, search within it, save, and exit. You need basic shell navigation and the `nano` editor. All practice files stay inside your home directory; no administrator access is needed.

Check whether nano is installed:

```bash
command -v nano
nano --version
```

If the command is unavailable, use the appropriate installation instructions in [Package Management](../05-package-management/README.md). Minimal server installations may omit it.

## 1. Prepare a practice configuration

Run this setup in one terminal. It creates a fresh directory for each run so an earlier exercise is not overwritten:

```bash
mkdir -p "$HOME/linux-basics-lab/editors"
nano_lab=$(mktemp -d "$HOME/linux-basics-lab/editors/nano.XXXXXX")
printf '%s\n' "$nano_lab"
printf '%s\n' 'service_name=training-app' 'port=8080' 'log_level=info' > "$nano_lab/service.conf"
cp -- "$nano_lab/service.conf" "$nano_lab/service.conf.before"
```

`mktemp -d` creates the directory and prints its unique path. The variable `nano_lab` holds that path for this terminal session. The `.before` file is your original copy. If you close the terminal, locate the printed directory before continuing.

This is a fictional configuration used only for editing practice. No application reads it, and changing it does not configure a real service.

## 2. Open the file and read the interface

```bash
nano "$nano_lab/service.conf"
```

The file name appears near the top, and keyboard hints appear near the bottom. Nano is modeless: ordinary typing inserts text. Use the arrow keys to move and Backspace or Delete to correct text.

In the hints, `^` means the Ctrl key. For example, `^O` means hold Ctrl and press O. `M-` normally means Alt; on terminals that do not transmit Alt combinations, pressing Esc and then the indicated key often works.

Use the displayed help for your installed version:

| Action | Common shortcut |
| --- | --- |
| Open help | `Ctrl+G` |
| Write the current buffer to a file | `Ctrl+O` |
| Exit the editor | `Ctrl+X` |
| Cancel an active prompt | `Ctrl+C` |
| Undo | `Alt+U` |
| Redo | `Alt+E` |

A **buffer** is the editor's in-memory copy of the file. Unsaved buffer changes are not yet written to disk.

## 3. Make a small change

Move to `log_level=info` and change only `info` to `debug`. Add a new line containing `enabled=yes`.

Before saving, read the three original settings and your new line. Check that you have not accidentally removed `=` or joined two settings onto one line. This habit matters when you later edit real configuration files.

To save:

1. Press `Ctrl+O`.
2. Review the proposed file name at the prompt.
3. Press Enter to write to that file.
4. Press `Ctrl+X` to exit.

If you exit with unsaved changes, nano asks what to do. Read the prompt: saving writes the changes, while declining to save discards the unsaved buffer. Prompt wording can vary with version and language.

## 4. Review the saved result

Back at the shell:

```bash
cat "$nano_lab/service.conf"
diff -u "$nano_lab/service.conf.before" "$nano_lab/service.conf"
```

The file should now contain:

```text
service_name=training-app
port=8080
log_level=debug
enabled=yes
```

In the diff, lines beginning with `-` show removed content and lines beginning with `+` show additions; the first header lines identify the compared files. `diff` returns status `1` when files differ, which is expected here. Status `0` means no differences, and a higher status indicates a problem.

## 5. Find text and use backups

Reopen the practice file. Activate Search using the shortcut displayed in nano's footer or help, type `port`, and press Enter. Older installations commonly use `Ctrl+W`; nano 8 and later also provide `Ctrl+F` for forward search. Consult `Ctrl+G` if your local key bindings differ.

You can ask nano to retain a backup when saving an existing file:

```bash
nano --backup "$nano_lab/service.conf"
```

The previous saved version is normally written with a `~` suffix. This convenience does not replace the separate original copy or a proper backup strategy. A backup next to the working file can be lost along with that directory.

For read-only inspection in nano:

```bash
nano --view "$nano_lab/service.conf"
```

The editor's view mode helps avoid accidental edits during that session; it is not a filesystem access-control mechanism.

## Common mistakes

| Symptom | What to check |
| --- | --- |
| Nano opens a blank buffer unexpectedly. | Check the file path; a mistyped name can refer to a new file. |
| Text changes on screen but not in `cat`. | Save the buffer to the intended path. |
| `Permission denied` when saving. | Inspect the file and parent-directory permissions before choosing a correction. |
| A browser intercepts a shortcut. | Focus the terminal and use the editor's displayed help; terminal behavior varies. |
| The editor command is launched with `sudo` for a home-directory file. | Use your normal account for these exercises. |

## Exercises

1. Change the practice port from `8080` to `9090`.
2. Save, exit, and inspect the diff against the original copy.
3. Reopen the file, make an unsaved change, and exit while deliberately discarding only that unsaved change.
4. Find `log_level` with the editor's Search function.

<details>
<summary>Sample solution</summary>

Open `nano "$nano_lab/service.conf"`, navigate to the port, and edit the number. Press `Ctrl+O`, Enter, then `Ctrl+X`. Inspect the result with:

```bash
diff -u "$nano_lab/service.conf.before" "$nano_lab/service.conf"
```

For the discard exercise, reopen the same file, type a temporary change, press `Ctrl+X`, and choose the prompt's option not to save. Reopening should show the last saved version. Discarding a buffer does not undo changes that were already saved.

</details>

## References

- [GNU nano manual](https://www.nano-editor.org/dist/latest/nano.html)
- [GNU nano online manual: help, backups, and view mode](https://www.nano-editor.org/manual.html)
- [GNU Diffutils manual](https://www.gnu.org/software/diffutils/manual/)

