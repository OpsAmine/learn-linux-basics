# Storage and Scheduling

## Objectives and prerequisites

You will inspect filesystems and disk usage, read a cron schedule, and list systemd timers. You need basic file and shell knowledge. Storage inspection is read-only. The optional cron exercise changes only your own user crontab; it needs a working cron installation and permission to use it.

## 1. Separate disks, filesystems, and directories

A block device is storage exposed by the kernel, such as a disk or partition. A filesystem organizes files. A **mount point** is the directory where a filesystem becomes visible. The filesystem containing `/home` may be the same one as `/`, or it may be separate.

```bash
lsblk -f
findmnt
findmnt --target "$HOME"
```

`lsblk -f` shows block devices with filesystem information. `findmnt` shows mounts; `--target` finds the filesystem containing a path, even when that path is not itself a mount point. Containers may show an overlay filesystem and a restricted device view. That is a consequence of their environment, not automatically a storage error.

`mount` attaches a filesystem to the directory tree; `umount` detaches it. `mount` with no operands displays existing mounts, but `findmnt` is usually clearer for inspection. Actual mounting requires a known device, an appropriate mount point, and authorization or an existing policy. Partitioning and formatting are outside this beginner lab.

## 2. Compare `df` and `du`

```bash
mkdir -p "$HOME/linux-basics-lab"
df -h "$HOME"
df -i "$HOME"
du -sh "$HOME/linux-basics-lab"
```

`df -h` reports filesystem capacity and usage in readable units. It answers, “How much space is left on the filesystem containing this path?” `du -sh` summarizes the disk space used by the directory's reachable contents. It answers a different question.

`df -i` shows inode use on filesystems where that measure is meaningful. A filesystem can run out of inodes because it contains many small files, even when some data capacity remains. A write can also fail because of quotas or a read-only mount.

Create a small, separate practice directory:

```bash
mkdir -p "$HOME/linux-basics-lab/admin/reports"
printf '%s\n' 'Training storage report' > "$HOME/linux-basics-lab/admin/reports/note.txt"
du -h --max-depth=1 "$HOME/linux-basics-lab/admin"
```

`--max-depth=1` is a GNU `du` option that limits the displayed directory depth. The reported size depends on the filesystem's allocation rules and existing files; a short text file may occupy more disk space than its byte length.

## 3. Investigate a nearly full filesystem

Start with the affected path, then inspect relevant directories you can read. Do not begin by deleting logs or package files.

```bash
df -h "$HOME"
df -i "$HOME"
findmnt --target "$HOME"
du -h --max-depth=1 "$HOME/linux-basics-lab"
```

Differences between `df` and `du` can result from filesystem metadata, snapshots, reserved space, files you cannot read, or deleted files still held open by a process. The last case explains why deleting a large log may not immediately release space.

If `lsof` is installed, `lsof +L1` lists visible open files whose link count is below one. An authorized administrator may run `sudo lsof +L1` for a wider view. Identify the responsible application and its supported log-reopening or restart procedure before taking action. Do not kill unfamiliar processes simply to reduce a number.

## 4. Read a user crontab

```bash
crontab -l
```

This lists your user's schedule. “No crontab for…” usually means you have not created one. A missing `crontab` command means cron tools are not installed; cron may also be absent from a minimal VM or container. A working `crontab` command does not prove the scheduler is running. Check your distribution's installed cron service before the optional exercise; common systemd unit names are `cron.service` on Debian/Ubuntu and `crond.service` on Fedora/RHEL-family systems, but inspect the available unit rather than assuming its name.

A user crontab line has five time fields followed by a command:

| Position | Field | Common values |
| --- | --- | --- |
| 1 | Minute | `0`–`59` |
| 2 | Hour | `0`–`23` |
| 3 | Day of month | `1`–`31` |
| 4 | Month | `1`–`12` |
| 5 | Day of week | `0`–`7`, with both `0` and `7` commonly meaning Sunday |

`*` means every allowed value; `1-5` is a range; `*/10` means every ten steps within the field. In common cron implementations, restricted day-of-month and day-of-week fields match when **either** day condition matches, so avoid guessing how a complex expression behaves.

### Optional user lab — changes your own schedule

First create the output directory and check the installed `date` path:

```bash
mkdir -p "$HOME/linux-basics-lab/admin"
command -v date
crontab -e
```

If `date` is `/usr/bin/date`, add this line in the crontab editor:

```cron
15 18 * * 1-5 /usr/bin/date >> "$HOME/linux-basics-lab/admin/cron.log" 2>&1
```

It appends a timestamp at **18:15, Monday through Friday**, using cron's configured timezone, usually the system timezone. If the executable path differs, use the path you observed. Save, exit, and run `crontab -l` to verify. Remove only this practice line with `crontab -e` when finished; `crontab -r` would remove your entire user crontab.

Cron has a smaller environment than an interactive shell and commonly uses `/bin/sh`. Use absolute executable paths, quote data paths, and capture output. A user crontab has no username field; `/etc/crontab` and `/etc/cron.d/` jobs have an additional user field. Do not copy formats between them unchanged.

## 5. Inspect systemd timers

On a systemd machine:

```bash
systemctl list-timers --all
systemctl --user list-timers --all
```

A timer activates another unit, usually a service of the same base name. Read the **NEXT**, **LAST**, and **ACTIVATES** columns. The second command queries your user manager, which may not exist in all sessions.

Timers support calendar schedules and intervals. They can integrate with service logging and, when configured appropriately, catch up certain missed calendar runs. Do not assume every timer or cron job catches up after a powered-off period. Creating custom timer units is a useful next step after you understand services.

## Common mistakes

| Mistake | Correction |
| --- | --- |
| Treating `df` and `du` as interchangeable | Use filesystem capacity and directory usage for their separate purposes. |
| Assuming “no space” always means full data blocks | Check inodes, quotas, and mount state. |
| Testing a command only in an interactive shell | Also account for the scheduled user's environment and paths. |
| Using `crontab -r` to remove one task | Edit the crontab and remove only the relevant line. |

## Practice

1. Identify the filesystem containing your home directory.
2. Display its space and inode usage.
3. Explain `0 9 * * 1` without installing it.
4. List timers if systemd is available.

<details>
<summary>Sample solution</summary>

```bash
findmnt --target "$HOME"
df -h "$HOME"
df -i "$HOME"
systemctl list-timers --all
```

`0 9 * * 1` means every Monday at 09:00 in the scheduler's timezone. The last command is specific to systemd; skip it on another init system.

</details>

## References

- GNU Coreutils: [df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html) and [du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html).
- Upstream util-linux manuals: [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html), [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html), and [mount](https://man7.org/linux/man-pages/man8/mount.8.html).
- [Cronie crontab format](https://man7.org/linux/man-pages/man5/crontab.5.html).
- [systemd timer manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html).
