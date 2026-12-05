# 🎓 Final practical lab : Inspect, report, back up, and restore

## Scenario

As Administrator, you have received sample data for an application: a log, a server inventory, and a configuration file. Your task is to inspect the files, produce a report, protect the configuration, and demonstrate that an archive can be restored correctly.

Every host, environment label, and event is fictional. No live application is involved. This lab runs as your ordinary user and modifies only the new practice directory. Allow roughly 45–90 minutes, depending on how often you consult the lessons.

## Prepare the lab

Open a terminal **in the repository root**, the directory containing the main README, and run. If preparation fails, stop and choose a new destination before attempting the tasks:

```bash
repo_dir=$PWD
lab_dir="$HOME/linux-basics-lab/lab"
bash scripts/create-lab.sh "$lab_dir" &&
    cd "$lab_dir" &&
    pwd
```

The helper creates a new directory with these files:

| File | Contents |
| --- | --- |
| `logs/app.log` | Six events: two INFO, two WARN, and two ERROR records |
| `data/servers.csv` | A header and four fictional server records |
| `config/app.conf` | Three simple `key=value` settings |

The helper refuses to run as root or replace an existing directory. To repeat the lab, choose a new destination and update the variable consistently:

```bash
# Run this from the repository root for a second attempt.
repo_dir=$PWD
lab_dir="$HOME/linux-basics-lab/lab-second-attempt"
bash scripts/create-lab.sh "$lab_dir" &&
    cd "$lab_dir"
```

Keep using the same terminal. If you open a new one, set `repo_dir` to the full location of your repository and `lab_dir` to your actual lab directory again.

## 📝 Task 1 — Understand the working directory

Display your username, current path, and the files beneath this lab. Find all regular `.log` files under `logs` without searching the rest of the machine.

**🚀 Success criteria:** you are an ordinary user, the working directory is the new lab, and the log search prints `logs/app.log`.

## 📝 Task 2 — Inspect the input

Read the configuration and inventory. Count the log lines. Show only ERROR records with their line numbers. Produce counts by severity using a pipeline.

**🚀 Success criteria:** six log records; ERROR entries on lines 3 and 5; two records of each severity.

## 📝 Task 3 — Work with structured text

Print only the hostnames whose inventory environment is `production`, excluding the header. This CSV deliberately contains no quoted fields, embedded commas, or embedded newlines, so the simple field splitting taught in chapter 07 is sufficient.

**🚀 Success criteria:** `lab-web-01` and `lab-db-01` are returned. These are dataset labels, not machines to connect to.

## 📝 Task 4 — Protect the configuration

Give only the owner read and write access to `config/app.conf`. Give only the owner read, write, and traversal access to the `config` directory. Inspect the result using symbolic and numeric output.

**🚀 Success criteria:** the file has mode `600`, the directory has mode `700`, and your own user can still read the configuration.

## 📝 Task 5 — Change and compare a setting

Create a backup copy of `config/app.conf`. Change `log_level=info` to `log_level=debug` without changing the other settings. Show a unified diff between the earlier and current files.

**🚀 Success criteria:** the diff shows one changed line. Remember that `diff` returns `1` when it finds differences.

## 📝 Task 6 — Produce a reusable report

Create a `reports` directory. Run the included summary script against `logs/app.log`, writing its output to `reports/summary.txt`. Read the report and verify its content.

**🚀 Success criteria:** the report shows six records, two warnings, and two errors. The script returns `0`.

## 📝 Task 7 — Create an archive and checksum

Create a `backups` directory. Archive `logs`, `data`, `config`, and `reports` into a compressed tar file under `backups`. Create and verify a SHA-256 checksum manifest. List the archive's members before extracting.

**🚀 Success criteria:** the checksum verification reports `OK`, and the archive contains the intended directories. Keeping `backups` outside the archived selection avoids including the archive inside itself.

## 📝 Task 8 — Prove that restoration works

Create a separate `restored` directory, extract the archive into it, and compare each restored directory with its source. Check the configuration file's permissions too.

**🚀 Success criteria:** all four content comparisons return `0`. The restored private configuration is still readable by you and not made broadly accessible. This verifies the sample files; it is not a test of every possible metadata or database recovery requirement.

## 📝 Task 9 — Diagnose an expected negative result

Search the log for a literal event text that is not present, capture the command's exit status immediately, and explain the result. Then use the summary script with a nonexistent filename and compare that failure with the previous result.

**🚀 Success criteria:** you distinguish “no grep match” from a script input error and from a shell syntax error.

## 💡 Solution

<details>
<summary>Expand after attempting all nine tasks</summary>

These commands assume that `repo_dir` and `lab_dir` were set during preparation. Existing reports and archives with the same names are replaced on a repeated run.

### 1. Inspect the workspace

```bash
cd "$lab_dir"
whoami
id -u
pwd
find . -maxdepth 2 -type f -print
find logs -type f -name '*.log' -print
```

### 2. Inspect the log

```bash
cat config/app.conf
cat data/servers.csv
wc -l < logs/app.log
grep -n -- ' ERROR ' logs/app.log
awk '{ print $2 }' logs/app.log | sort | uniq -c
```

The severity counts will normally appear in alphabetical order: ERROR, INFO, WARN.

### 3. Filter the inventory

```bash
awk -F, 'NR > 1 && $2 == "production" { print $1 }' data/servers.csv
```

### 4. Apply private permissions

```bash
chmod 600 config/app.conf
chmod 700 config
ls -ld config
ls -l config/app.conf
stat -c '%a %n' config config/app.conf
cat config/app.conf
```

### 5. Edit and compare

```bash
cp -i -- config/app.conf config/app.conf.before
sed 's/^log_level=info$/log_level=debug/' config/app.conf.before > config/app.conf
diff -u config/app.conf.before config/app.conf
printf 'Diff status: %s\n' "$?"
```

The input to `sed` is the backup file, so redirecting the result into `app.conf` does not truncate the file being read. On a repeated run, decline an overwrite prompt if you want to preserve the original backup.

### 6. Produce the report

```bash
mkdir -p reports
bash "$repo_dir/examples/summarize-log.sh" logs/app.log > reports/summary.txt
printf 'Summary status: %s\n' "$?"
cat reports/summary.txt
```

Expected file contents:

```text
Records: 6
Warnings: 2
Errors: 2
```

### 7. Archive and verify the checksum

```bash
mkdir -p backups
tar -czf backups/lab-backup.tar.gz logs data config reports
sha256sum backups/lab-backup.tar.gz > backups/lab-backup.tar.gz.sha256
sha256sum -c backups/lab-backup.tar.gz.sha256
tar -tzf backups/lab-backup.tar.gz
```

Run the checksum check from the lab root, because the manifest records the relative path `backups/lab-backup.tar.gz`.

### 8. Restore and compare

Use a new empty restore directory for each attempt. If creating it or extracting the archive fails, stop and resolve the error before comparing files.

```bash
if mkdir restored && tar -xzf backups/lab-backup.tar.gz -C restored; then
    for directory in logs data config reports; do
        diff -r "$directory" "restored/$directory"
        comparison_status=$?
        printf '%s comparison status: %s\n' "$directory" "$comparison_status"
    done
    stat -c '%a %n' restored/config restored/config/app.conf
else
    printf 'Restore did not complete; inspect the error before continuing.\n' >&2
fi
```

A failed `mkdir restored` may mean that the directory already exists. The conditional prevents extraction into that existing destination; do not assume an earlier restore contains only the current attempt's files.

### 9. Interpret the statuses

```bash
grep -F -- 'EVENT_THAT_IS_NOT_PRESENT' logs/app.log
grep_status=$?
printf 'Grep status: %s\n' "$grep_status"
bash "$repo_dir/examples/summarize-log.sh" no-such-log-file.log
script_status=$?
printf 'Script status: %s\n' "$script_status"
```

Here, `grep` returns `1` because it found no match. The summary script returns `1` because its input check failed and prints a message on standard error. Exit status numbers have meaning within the individual program's documented interface; equal numbers do not necessarily mean identical causes.

</details>

## ✅ Completion record
- You can explain each path and option used in the solution.
- Your summary contains the expected counts.
- Your private configuration has the expected permissions.
- You verified the archive checksum.
- You restored to a separate directory and compared the contents.
- You can distinguish expected negative results from operational errors.

## 🔑 Related lessons and references

- [Files, permissions, links, and archives](../03-working-with-files-and-directories/README.md)
- [Data processing](../07-data-processing/README.md)
- [Safe shell scripting](../10-best-practices/01-safe-shell-scripting.md)
- [Troubleshooting and maintenance](../10-best-practices/02-troubleshooting-and-maintenance.md)
- [GNU Tar manual](https://www.gnu.org/software/tar/manual/html_node/index.html)
- [GNU Coreutils: SHA-2 utilities](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html)

[Lab index](README.md) · [Repository home](../README.md)
