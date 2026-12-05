# Troubleshooting and maintenance

## Objectives and prerequisites

Investigate failures in a repeatable order, keep useful evidence, protect configuration, and verify recovery. Complete the file, administration, and networking lessons first. Most commands here inspect information or operate on your own sample files.

## 1. Follow a small troubleshooting loop

1. **Describe the failure.** Record the exact command, error, time, user, and affected host.
2. **Establish scope.** Is one file affected, one account, one application, or the whole machine?
3. **Inspect relevant evidence.** Check paths, permissions, capacity, service state, and logs as appropriate.
4. **Form one hypothesis.** Explain what observation would support or reject it.
5. **Make one controlled change.** Understand how to undo it before applying it.
6. **Verify the original operation.** A successful configuration command does not prove the application works.
7. **Document the result.** Keep the cause, change, verification, and any follow-up together.

For a reproducible command failure, capture output and status separately:

```bash
mkdir -p "$HOME/linux-basics-lab/troubleshooting"
cd "$HOME/linux-basics-lab/troubleshooting"
ls /path-that-does-not-exist > command-output.txt 2> command-error.txt
command_status=$?
printf 'Exit status: %s\n' "$command_status"
cat command-error.txt
```

The path is deliberately nonexistent. Capturing `$?` immediately preserves the failing command's status. Report the original error message instead of paraphrasing it as “Linux is broken.” Review diagnostic output for credentials or private information before sharing it.

## 2. Diagnose frequent errors

| Symptom | Useful checks | What the evidence tells you |
| --- | --- | --- |
| `command not found` | `command -v commandname`, inspect `PATH`, check package installation | Missing software and a missing search path are different problems. |
| `No such file or directory` | `pwd`, `ls -l`, filename case, symlink target | The command may be using a relative path from the wrong directory. |
| `Permission denied` | `id`, `ls -l file`, `ls -ld parent` | File permissions and directory traversal permissions both matter. |
| `No space left on device` | `df -h`, `df -i`, `du -sh directory` | Block capacity and inode exhaustion are separate possibilities. |
| A service failed | `systemctl status UNIT`, `journalctl -u UNIT -b` | State and logs help identify the actual startup failure. |
| A hostname cannot be resolved | `getent ahosts hostname`, configured resolver status | Name resolution is distinct from network routing. |
| Connection refused | Confirm destination, port, and listener with `ss -lnt` on the server | No listener or an explicit rejection may be involved. |
| Connection timed out | Inspect routes, firewall policy, and remote availability | A timeout alone does not identify the exact failing component. |

`UNIT`, `hostname`, and `commandname` in this table are placeholders. Replace them with the actual service or command. If ordinary permission bits look correct, ACLs, a read-only mount, SELinux, or AppArmor may add constraints. Inspect the relevant policy and logs; do not disable a security mechanism as an unexplained workaround.

## 3. Understand resource evidence

```bash
uptime
free -h
df -h
df -i
```

Load average, memory use, and filesystem usage describe different resources. Linux uses memory for caches, so a small `free` number alone does not establish memory pressure; the `available` estimate is often more useful. Load average is not a CPU percentage, and can include tasks waiting in uninterruptible sleep.

If disk usage looks unexpected, inspect the relevant directory with `du` and confirm which filesystem contains it. `df` measures filesystem allocation, while `du` estimates reachable file usage; deleted files still open by a process are one reason they can disagree. Chapter 08 explains the tools and visibility limitations.

## 4. Preserve configuration before changing it

Practice with a file you own:

```bash
cd "$HOME/linux-basics-lab/troubleshooting"
printf 'log_level=info\n' > app.conf
cp -i -- app.conf app.conf.before
printf 'log_level=debug\n' > app.conf
diff -u app.conf.before app.conf
```

`cp -i` asks before replacing an existing backup. `diff` returns `0` for identical files, `1` for differences, and a higher status for trouble. Seeing status `1` after a deliberate edit is expected.

For a real configuration change, also identify its owner, permissions, associated service, validation command, and rollback procedure. Some applications provide a configuration test; the exact command belongs to that application's documentation. Validate before a reload or restart, then check both logs and the user-facing function.

For an authorized system configuration edit, `sudoedit /path/to/config` is often useful because the editor itself runs as your user. It still requires sudo policy authorization. The path must be an actual, intended configuration file; do not execute it as a literal example.

## 5. Create and verify a small backup

An archive that was successfully written is only the start of backup verification. Restore it to a separate location and compare its contents.

The following commands create or replace the named practice archive and checksum manifest. Use a fresh lesson directory to preserve older attempts.

```bash
mkdir -p source
printf 'Important sample data\n' > source/notes.txt
tar -czf source-backup.tar.gz source
sha256sum source-backup.tar.gz > source-backup.tar.gz.sha256
sha256sum -c source-backup.tar.gz.sha256
tar -tzf source-backup.tar.gz
if mkdir restored; then
    tar -xzf source-backup.tar.gz -C restored &&
        diff -r source restored/source
else
    printf 'Choose a new empty restore directory before continuing.\n' >&2
fi
```

`tar -t` lists before extraction. Extraction goes into a new, separate practice directory; the conditional skips extraction if creating that directory fails. `diff -r` compares the restored directory with the original only after extraction succeeds. For this tiny tree of regular sample files, no diff output and exit status `0` mean the contents match. Stop if any archive or checksum command reports a failure.

A checksum detects whether bytes match the recorded digest. It does not establish authenticity if an attacker can replace both the archive and its checksum. Likewise, this simple exercise does not prove preservation of every ownership, ACL, extended-attribute, or application-consistency requirement. Real backups need an appropriate tool, retained history, separate storage, and periodic restore tests.

## 6. Maintain clear boundaries

Keep configuration changes in version control when appropriate, excluding credentials and private keys. Separate practice work from production systems. Review package transactions and perform service-affecting maintenance during an agreed window. Keep a second access path available for remote networking changes.

Document a maintenance action with a short template:

```text
Purpose:
Host and environment:
Starting state:
Change performed:
Validation result:
Rollback method:
Remaining issues:
```

Choose a minimal fix supported by evidence. Broad recursive permission changes, unrestricted administrator sessions, and unexplained service restarts make later diagnosis harder.

## Common mistakes

- **Restarting before reading logs:** capture the relevant state first when practical.
- **Checking only free disk blocks:** check inodes and the actual target filesystem as well.
- **Deleting unknown files to recover space:** first identify the owning application and retention policy.
- **Treating a snapshot as the only backup:** it may share the same failure domain as the original storage.
- **Assuming extraction preserves every metadata type:** verify the properties that your recovery needs.

## Exercises

1. Explain three distinct causes of `Permission denied`.
2. Capture a failing command's error and exit status in your workspace.
3. Restore the sample archive into a second empty directory and compare the restored content.
4. Change the restored note and observe how the comparison changes.

<details>
<summary>Sample solution</summary>

Missing file access, missing search permission on a parent directory, and an ACL or mandatory security policy can each deny access. Mount options and application identity can also matter.

```bash
if mkdir second-restore && tar -xzf source-backup.tar.gz -C second-restore; then
    diff -r source second-restore/source
    printf 'Comparison status: %s\n' "$?"
    printf 'Changed copy\n' >> second-restore/source/notes.txt
    diff -r source second-restore/source
    printf 'Comparison status: %s\n' "$?"
else
    printf 'Restore failed; choose a new directory or correct the archive error.\n' >&2
fi
```

The initial comparison should return `0`; after the deliberate change, it should return `1`.

</details>

## References

- [GNU Diffutils manual](https://www.gnu.org/software/diffutils/manual/html_node/index.html)
- [GNU Tar manual](https://www.gnu.org/software/tar/manual/html_node/index.html)
- [GNU Coreutils: SHA-2 utilities](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html)
- [systemd: journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [sudo project: sudoedit](https://www.sudo.ws/docs/man/sudoedit.man/)
