# 📖 Editing with Vim

## Objectives and prerequisites

Use Vim's modes, navigate a file, edit text, undo, search, replace, save, and quit. Basic shell navigation and file-copy skills are sufficient. This lesson uses ordinary files under your home directory and does not require `sudo`.

Check availability first:

```bash
command -v vim
vim --version
```

Some distributions install a minimal `vi` implementation instead of full Vim. Use the package-management chapter to install the appropriate Vim package if needed. A command named `vi` is not guaranteed to provide every Vim feature.

## 1. Create an isolated practice file

Run these commands in one terminal:

```bash
mkdir -p "$HOME/linux-basics-lab/editors"
vim_lab=$(mktemp -d "$HOME/linux-basics-lab/editors/vim.XXXXXX")
printf '%s\n' "$vim_lab"
printf '%s\n' 'service_name=training-app' 'port=8080' 'log_level=info' > "$vim_lab/service.conf"
cp -- "$vim_lab/service.conf" "$vim_lab/service.conf.before"
vim "$vim_lab/service.conf"
```

The unique directory keeps previous exercises intact. Keep this terminal session open so `vim_lab` continues to point to it. The sample file is fictional and has no effect on a real service.

## 2. Understand modes before typing

Vim interprets keystrokes differently according to its mode:

| Mode | Purpose | How to reach it |
| --- | --- | --- |
| Normal | Move, delete, copy, and run editing commands. | Press Esc. |
| Insert | Insert ordinary text. | Press `i` from Normal mode. |
| Command-line | Enter commands such as `:w` and `:q`. | Press `:` from Normal mode. |
| Visual | Select text for an operation. | Press `v` from Normal mode. |

Vim normally starts in Normal mode. If you are unsure of the current mode, press Esc before issuing a command. In Insert mode, typing `:q` inserts those characters instead of quitting.

## 3. Learn to save and leave

The following are **Vim commands typed inside the editor**, not Bash commands. Press Esc first, type the command, then press Enter.

| Vim command | Result |
| --- | --- |
| `:w` | Save the current buffer. |
| `:q` | Quit if there are no unsaved changes preventing it. |
| `:wq` | Save and quit. |
| `:q!` | Quit this single-file session and discard unsaved changes. |
| `:help` | Open Vim help. |

In this lesson only one file is open. When you later work with multiple windows and buffers, quitting one window is different from quitting every window.

`:q!` does not restore an older on-disk version. It discards edits made since the last save. Use the `.before` copy to compare with the original exercise file.

## 4. Move and edit

In Normal mode, arrow keys work in typical terminals. Vim also provides:

| Keys | Action |
| --- | --- |
| `h`, `j`, `k`, `l` | Left, down, up, right. |
| `gg` / `G` | First / last line. |
| `0` / `$` | Start / end of the line. |
| `w` | Move to the start of the next word. |
| `i` / `a` | Insert before / after the cursor. |
| `o` | Open a new line below and enter Insert mode. |
| `x` | Delete the character under the cursor. |
| `dd` | Delete the current line. |
| `yy`, then `p` | Copy a line, then paste it below the current line. |
| `u` / `Ctrl+R` | Undo / redo. |

Practice adding a setting:

1. Press Esc, then `G` to move to the last line.
2. Press `o` to create a line below it.
3. Type `enabled=yes`.
4. Press Esc, then type `:w` and press Enter.

To try deletion safely, press `dd` in Normal mode and then `u` to undo it. Save only after checking the file's content.

## 5. Search and replace

From Normal mode, type `/port` and press Enter. Use `n` for the next match and `N` for the previous match. Search patterns can be regular expressions; this exercise uses simple words.

To change `info` to `debug` on the current line, move to that line and run:

```vim
:s/info/debug/
```

To search the whole file and ask before each replacement:

```vim
:%s/info/debug/gc
```

`%` selects all lines, `s` substitutes text, `g` applies to all matches on each selected line, and `c` asks for confirmation. At each prompt, `y` accepts and `n` skips; read the prompt for other choices. If you already changed the only occurrence, a no-match message is expected.

For a real configuration file, choose a precise pattern and inspect each affected setting. A broad replacement can change comments or unrelated values.

## 6. Inspect the result outside Vim

Save and quit, then run:

```bash
cat "$vim_lab/service.conf"
diff -u "$vim_lab/service.conf.before" "$vim_lab/service.conf"
```

The diff should show only your intended changes. A difference produces exit status `1`; it does not by itself indicate a failed comparison.

For more guided keyboard practice, run `vimtutor` if your Vim package provides it. Its interactive exercises are a useful next step after you can confidently save and exit.

## Common mistakes

| Symptom | Correction |
| --- | --- |
| Letters trigger commands instead of appearing as text. | Press `i` to enter Insert mode. |
| `:wq` appears inside the file. | Undo that text, press Esc, then enter the command. |
| Quit refuses because the buffer changed. | Choose whether to save with `:wq` or discard unsaved changes with `:q!`. |
| A swap-file warning appears. | Check for another editing session or interrupted work before choosing recovery or deleting anything. |
| Saving a real configuration produces an application error. | Review the diff and use the application's configuration validator before reloading it. |

## Exercises

1. Add `enabled=yes` and save the file.
2. Replace `info` with `debug`, using a confirmation prompt.
3. Delete a line, undo the deletion, and verify the line returns.
4. Quit and inspect the difference against the original copy.

<details>
<summary>Sample solution</summary>

From Normal mode, use `G`, then `o`, type `enabled=yes`, and press Esc. Run `:%s/info/debug/gc` and confirm the intended replacement. Test `dd` followed by `u`, then save and quit with `:wq`. At the shell, run `diff -u "$vim_lab/service.conf.before" "$vim_lab/service.conf"`.

</details>

## References

- [Vim user manual: first steps](https://vimhelp.org/usr_02.txt.html)
- [Vim user manual: small changes](https://vimhelp.org/usr_04.txt.html)
- [Vim user manual: substitution and ranges](https://vimhelp.org/usr_10.txt.html)
