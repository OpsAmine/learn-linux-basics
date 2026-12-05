# Services and Logs

## Objectives and prerequisites

You will inspect a service, understand its startup settings, and find related logs. Complete [Processes and resources](01-processes-and-resources.md) first. This lesson applies to systems with **systemd as their system manager**. Some containers, distributions, and WSL configurations use a different arrangement.

Most inspection commands work as a normal user, although journal access may be restricted. Commands that change system services are marked as optional administrator examples for a disposable VM.

## 1. Check the environment

```bash
ps -p 1 -o comm=
```

On a typical systemd installation, PID 1 is `systemd`. Having the `systemctl` executable installed does not by itself prove a running system manager is available. If you receive “System has not been booted with systemd” or a bus connection error, use a suitable VM for this lesson instead of repeating the command with `sudo`.

A **unit** is an object managed by systemd. Unit types include services (`.service`), sockets (`.socket`), timers (`.timer`), and mounts (`.mount`). A service can be started at boot, by a dependency, by a socket, or manually.

## 2. Inspect service state

```bash
systemctl list-units --type=service --state=running
systemctl --failed
systemctl status systemd-journald.service --no-pager
systemctl is-active systemd-journald.service
```

`list-units` shows units currently known to the manager. `--failed` narrows the list to failures. `status` combines state information with recent log excerpts, while `is-active` gives a concise result and exit status.

Read the **Loaded**, **Active**, and process information in the status output. `active (running)` is typical for a daemon. `active (exited)` can be normal for a one-shot service that completed its work. “Active” alone does not prove that an application is responding correctly to its clients.

`status` and `is-active` can return nonzero statuses for stopped or missing units. That is useful state information, not necessarily a malfunction of `systemctl`.

## 3. Distinguish running state from startup configuration

| Operation | Effect |
| --- | --- |
| `start` | Start a unit now. |
| `stop` | Stop it now; other activation mechanisms may start it again. |
| `restart` | Stop and start it; clients may be interrupted. |
| `reload` | Ask the application to reload configuration, if supported. |
| `enable` | Configure the unit's installation links, commonly for future boot activation. |
| `disable` | Remove those links; this alone does not stop a running unit. |

The running state and enabled state are separate. An enabled service may be stopped; a disabled service may be running. Some units are `static` and are activated through dependencies rather than enabled directly.

Inspect an installed unit's startup state:

```bash
systemctl list-unit-files --type=service
systemctl is-enabled systemd-journald.service
```

### Optional disposable VM lab — requires administrator authorization

Only use the following example if **Nginx is installed in your own training VM** and you intend to start it. Starting a network service can create a listening port. This is an example of service control, not an instruction to install Nginx on another machine.

```bash
sudo systemctl start nginx.service
systemctl status nginx.service --no-pager
```

If you also intend it to start through its configured boot target:

```bash
sudo systemctl enable nginx.service
systemctl is-enabled nginx.service
```

`enable --now` combines enabling with starting. To undo this particular optional exercise, if you enabled and started Nginx only for the lab, use `sudo systemctl disable --now nginx.service`. Do not disable a service that was already required by the VM.

## 4. Account for distribution differences

The OpenSSH server is commonly named `ssh.service` on Debian/Ubuntu and `sshd.service` on Fedora/RHEL-family systems. Some installations use socket activation. Check what actually exists:

```bash
systemctl list-unit-files 'ssh*'
```

A missing unit may mean the server package is not installed or the distribution uses another name. Do not restart or disable SSH while learning over an SSH connection. Inspecting the unit and its logs is sufficient for this chapter.

## 5. Read logs with `journalctl`

```bash
journalctl -b --no-pager -n 30
journalctl -u systemd-journald.service -b --no-pager -n 20
journalctl --since '30 minutes ago' --no-pager
journalctl -b -p warning --no-pager
```

`-b` restricts the output to the current boot. `-u` selects a unit. `-n` limits the number of entries. `--since` selects a time window. `-p warning` includes warning and more severe priorities. Add enough context to avoid drawing conclusions from an isolated message.

For a live view:

```bash
journalctl -f -u systemd-journald.service
```

Stop following with **Ctrl+C**. Limited output can mean your account lacks access, no matching records exist, or logs have expired. If authorized, an administrator can use `sudo journalctl` to inspect the system journal. Persistent storage and retention determine whether earlier boots remain available:

```bash
journalctl --list-boots
```

Applications may also write their own files under `/var/log` or a configured directory. The journal is not the only possible logging destination.

## 6. Reboot and power off deliberately

Rebooting affects every user and service. On your disposable VM, after saving work and confirming that no other workload relies on it, `sudo systemctl reboot` restarts the machine; `sudo systemctl poweroff` shuts it down. These are alternative maintenance actions, not routine diagnostics. A remote session disconnects when the machine goes down.

## Common mistakes

| Mistake | Correction |
| --- | --- |
| Assuming `enable` starts the service immediately | Inspect current state separately or deliberately use `--now`. |
| Restarting before checking logs | Capture the state, timestamps, and relevant error first. |
| Assuming every distribution uses the same unit name | List installed units. |
| Treating an active daemon as a complete health check | Also test the application's expected behavior. |

## Practice

1. Identify PID 1.
2. List failed units without changing their state.
3. Show the last ten available journal records from this boot.
4. Explain why a disabled service can still be running.

<details>
<summary>Sample solution</summary>

```bash
ps -p 1 -o comm=
systemctl --failed
journalctl -b -n 10 --no-pager
```

Disabling removes installation links but does not itself stop an already-running service. Manual starts, dependencies, and sockets are additional activation paths. Results depend on the VM and your journal permissions.

</details>

## References

- [systemd: systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html).
- [systemd: journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html).
- [systemd: service units](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html).
- [Ubuntu Server: OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/).
