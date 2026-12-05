# 03. Working with Files and Directories

File operations are the foundation of everyday Linux work. This chapter teaches how to inspect and organize files, find the right paths, create archives, and control access without making unnecessary changes to the rest of the system.

## Prerequisites

Complete [Getting Started with the Terminal](../02-getting-started-with-the-terminal/README.md). You should understand absolute paths, quoted variables, and output redirection. Use an ordinary account. Only the explicitly marked ownership example uses `sudo`.

## Lessons

| Order | Lesson | What you will learn |
| --- | --- | --- |
| 03.1 | [Files and directories](01-files-and-directories.md) | Inspect, create, copy, move, and remove practice files. |
| 03.2 | [Search, links, and archives](02-search-links-and-archives.md) | Find paths, distinguish link types, and create and verify an archive. |
| 03.3 | [Permissions and ownership](03-permissions-and-ownership.md) | Interpret access bits, choose file modes, and understand owners, groups, and `umask`. |

## Learning outcomes

You should finish this chapter able to manage a small directory tree, explain how deletion differs from moving a file to a desktop trash folder, and make an archive that you can restore into a separate directory. You should also be able to diagnose basic access problems by inspecting both the file and its parent directories.

Each lesson uses a different directory under `$HOME/linux-basics-lab/`. Setup commands can replace their named sample files. Run examples in order and inspect paths before deleting or changing anything.

## Completion checklist

- [ ] I can inspect a file's content type, metadata, and ownership.
- [ ] I can predict whether a copy creates a file or places one inside a directory.
- [ ] I can distinguish `rm` from desktop trash operations.
- [ ] I quote `find` patterns so the shell does not expand them prematurely.
- [ ] I can explain when a symbolic link becomes broken.
- [ ] I can create, list, extract, and compare an archive.
- [ ] I understand why directory execute permission matters.
- [ ] I can choose a suitable mode without granting everyone write access.

[Previous chapter: Getting Started with the Terminal](../02-getting-started-with-the-terminal/README.md) | [Repository home](../README.md) | [Next chapter: User and Group Management](../04-user-and-group-management/README.md)
