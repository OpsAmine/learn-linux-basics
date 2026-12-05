# Processes and Resources

## Objectives and prerequisites

You will identify running programs, inspect CPU and memory information, and control a process that you started yourself. You need basic terminal skills. The examples require Bash and the common `procps`/`procps-ng` tools, usually installed on full Linux distributions. No administrator access is needed for the lab.

## 1. Understand processes and PIDs

A **program** is executable code. A **process** is a running instance of that code. Each process has a process ID (**PID**), an owner, and a parent process. One program can create multiple processes, and a service may contain several processes.

```bash
ps
ps -u "$(id -u)" -o pid,ppid,stat,comm
ps -e -o pid,ppid,user,stat,comm
```

The first command normally lists a small selection associated with your user and terminal. The second selects your processes. The third selects all visible processes. `-o` explicitly chooses columns, making the output easier to interpret.

| Column | Meaning |
| --- | --- |
| `PID` | Process identifier |
| `PPID` | Parent process identifier |
| `USER` | Owning account |
| `STAT` | Process state plus optional flags |
| `COMMAND` / `COMM` | Command name, depending on the requested format |

Common state letters include `R` for runnable, `S` for interruptible sleep, `T` for stopped, `D` for uninterruptible sleep, and `Z` for zombie. A sleeping process is often healthy: it may simply be waiting for work. A zombie has already exited and awaits collection of its exit status by its parent; sending it another termination signal does not solve that condition.

## 2. Inspect CPU and memory

```bash
top
```

`top` repeatedly refreshes process and system information. Press **P** to sort by CPU, **M** to sort by memory, and **q** to quit in common procps-ng configurations. Press **h** for the installed version's help. A busy multithreaded process may report more than 100% CPU when usage is expressed relative to one logical CPU.

For a quick snapshot:

```bash
free -h
uptime
nproc
```

In `free`, pay attention to **available**, an estimate of memory available for new applications without swapping. Linux uses memory for caches, so a small **free** value alone does not show that the system is out of memory. Column calculations vary between tool versions; combine the output with workload behavior and logs.

`uptime` includes load averages over approximately 1, 5, and 15 minutes. Linux load includes runnable tasks and tasks in uninterruptible sleep, often related to I/O. It is not a CPU percentage. Compare it with CPU capacity and other observations; a large value can reflect disk waits as well as CPU demand. `nproc` reports processing units available to the calling process, which may be restricted in a container.

Avoid drawing a conclusion from one sample. A short spike during package installation may be expected; a sustained change deserves closer inspection.

## 3. Start and stop your own background process

Run this sequence in the **same Bash terminal**:

```bash
sleep 300 &
lab_pid=$!
printf 'Practice PID: %s\n' "$lab_pid"
ps -p "$lab_pid" -o pid,user,stat,comm
jobs -l
```

`&` starts the command in the background. `$!` is the PID of the most recent asynchronous command. `jobs` lists jobs managed by this shell, whereas `ps` inspects operating-system processes. A different terminal has a different job table.

After confirming that the PID belongs to your `sleep` command, request termination:

```bash
kill -TERM "$lab_pid"
wait "$lab_pid"
process_status=$?
printf 'Exit status after termination: %s\n' "$process_status"
```

`kill` sends a signal; it does not always kill a process immediately. `TERM` asks a process to terminate and allows an application to handle the request. `wait` collects the result of this child process; termination by a signal normally gives a nonzero status, commonly `143` for SIGTERM in Bash.

Do this promptly while the practice process is still running. PIDs can be reused after a process exits. Never copy an old PID from someone else's output and assume it still identifies the same process.

`KILL` cannot be handled by an application and prevents normal application cleanup. It is an escalation for a confirmed unresponsive process after appropriate investigation, rather than the first step in this exercise. For a managed service, prefer its service manager to signaling an arbitrary child.

## 4. Practice interactive job control

Start a fresh foreground task:

```bash
sleep 300
```

Press **Ctrl+Z** to suspend it and return to Bash. Then enter:

```bash
jobs
bg
jobs
fg
```

`bg` resumes the current job in the background. `fg` brings it to the foreground. Now press **Ctrl+C** to interrupt it. Ctrl+C usually sends SIGINT to the foreground process group; Ctrl+Z usually stops it. They do not mean the same thing.

Job control belongs to an interactive shell. It is not a reliable way to run a permanent production service, and a background process is not automatically protected from terminal logout.

## Common mistakes

| Mistake | Better approach |
| --- | --- |
| Killing a process based only on its name | Inspect PID, owner, and purpose first. |
| Treating every sleeping process as hung | Check its expected behavior and state over time. |
| Assuming `jobs` shows every system process | Use `ps` for system-wide process inspection. |
| Treating load average as CPU utilization | Check CPU, I/O, process state, and available resources together. |

## Practice

1. Display your processes with PID, parent PID, and command name.
2. Start `sleep 120` in the background and record its PID immediately.
3. Verify its identity, terminate it with SIGTERM, and collect its exit status.
4. Explain the difference between memory marked `free` and `available`.

<details>
<summary>Sample solution</summary>

```bash
ps -u "$(id -u)" -o pid,ppid,comm
sleep 120 &
exercise_pid=$!
ps -p "$exercise_pid" -o pid,user,comm
kill -TERM "$exercise_pid"
wait "$exercise_pid"
exercise_status=$?
printf 'Result: %s\n' "$exercise_status"
free -h
```

`free` is unused memory. `available` estimates what could be used for new applications without swapping, including memory that can be reclaimed. The numerical values will differ on each machine.

</details>

## References

- Upstream procps-ng manuals: [ps](https://man7.org/linux/man-pages/man1/ps.1.html), [top](https://man7.org/linux/man-pages/man1/top.1.html), [free](https://man7.org/linux/man-pages/man1/free.1.html), and [uptime](https://man7.org/linux/man-pages/man1/uptime.1.html).
- [GNU Bash manual: job control](https://www.gnu.org/software/bash/manual/html_node/Job-Control.html).
- [Linux signal overview](https://man7.org/linux/man-pages/man7/signal.7.html).
