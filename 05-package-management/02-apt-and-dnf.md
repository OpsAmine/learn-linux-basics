# APT and DNF

## Objectives and prerequisites

Search for packages, understand update operations, and review installation or removal plans. Complete [Packages and Repositories](01-packages-and-repositories.md). Follow **only the section for your distribution**. Administrative examples change your system and belong in a disposable VM.

The example utility is `tree`, which displays directory contents hierarchically. If it is already installed, inspect it and skip the installation/removal exercise. Repository access, package availability, and sudo permissions depend on your environment.

## 1. Debian and Ubuntu: APT

### Search and inspect

```bash
apt search tree
apt show tree
dpkg -l tree
```

`search` finds matching packages; it can return more than the exact package name. `show` displays package metadata. `dpkg -l` checks local installation state and may report that no matching package is known.

Repository queries depend on downloaded metadata. If results seem stale, the metadata-refresh step below may be needed.

### Optional disposable VM lab — requires sudo

Refresh the local package index:

```bash
sudo apt update
```

This downloads repository information. It **does not upgrade installed applications**. Read any errors before continuing; a failed source refresh can leave old metadata available.

Inspect pending upgrades:

```bash
apt list --upgradable
```

To apply ordinary package upgrades in your lab:

```bash
sudo apt upgrade
```

Review the transaction and confirmation prompt. APT `upgrade` can install new dependencies but does not remove installed packages. `full-upgrade` can remove packages to resolve an upgrade and requires a separate, careful review. Neither command replaces the distribution's documented procedure for changing to a new operating-system release.

Preview the installation without applying it:

```bash
apt-get --simulate install tree
```

APT's `apt` interface is intended mainly for interactive use; `apt-get` is commonly used for scripting and supports this simulation. A simulation is a planning aid: repository state or system state can change before a real installation.

If you choose to install the package:

```bash
sudo apt install tree
```

Verify the outcome:

```bash
tree --version
dpkg -l tree
```

### Remove, purge, and autoremove

Only remove `tree` if you installed it specifically for this practice. Run the operation you intend, not every example automatically.

```bash
sudo apt remove tree
```

`remove` normally leaves package-managed configuration behind. To remove that remaining configuration as well:

```bash
sudo apt purge tree
```

`purge` does not generally erase an application's data or configuration in users' home directories. It is not a secure-data-erasure operation.

Preview automatically installed dependencies that are no longer needed:

```bash
apt-get --simulate autoremove
```

If the proposed list is appropriate for your VM, the corresponding real command is:

```bash
sudo apt autoremove
```

Read the entire removal list. Packages you still want may need to be marked as manually installed instead of removed; see `man apt-mark`.

## 2. Fedora and RHEL-family systems: DNF

### Search and inspect

```bash
dnf --version
dnf search tree
dnf info tree
rpm -q tree
```

Queries may refresh cached metadata. Version information identifies whether your `dnf` command uses DNF4 or DNF5. Read the installed command's help when a subcommand differs from this lesson.

For DNF4, check for available updates with:

```bash
dnf check-update
```

For DNF5, use its documented command:

```bash
dnf check-upgrade
```

These checks can return status `100` when updates are available. That specific result is not a failed update operation; no packages have been upgraded by the check.

### Optional disposable VM lab — requires sudo

Refresh repository metadata explicitly:

```bash
sudo dnf --refresh makecache
```

To upgrade packages in your lab:

```bash
sudo dnf upgrade
```

Review the complete proposed transaction. Upgrades can affect dependencies and replace packages. This operation is distinct from a major distribution-release upgrade.

To inspect an installation transaction and automatically decline confirmation:

```bash
sudo dnf --assumeno install tree
```

This can still refresh metadata and write caches; it is not a promise of zero filesystem activity. To proceed with installation interactively:

```bash
sudo dnf install tree
```

Check the result:

```bash
tree --version
rpm -q tree
```

If you installed the package only for this lesson, remove it after reviewing the full transaction:

```bash
sudo dnf remove tree
```

DNF may also propose unused dependencies, depending on its configuration. DNF does not offer an exact counterpart to APT's `purge` semantics; treatment of configuration files follows RPM packaging rules. Do not assume `remove` deletes every application-created file.

## 3. Read errors before retrying

| Situation | Useful next step |
| --- | --- |
| Package is not found. | Verify spelling, distribution release, enabled repositories, and metadata refresh results. |
| Another package manager holds a lock. | Let the active transaction finish; investigate its process before taking action. Do not delete lock files blindly. |
| Download or DNS failure. | Check connectivity and name resolution using Chapter 09. |
| Signature verification fails. | Check the system clock and official repository/key configuration. Keep verification enabled. |
| Transaction proposes unexpected removals. | Decline it and investigate the dependency conflict. |

Avoid adding `-y` while learning: the confirmation prompt is your opportunity to review the plan. A package transaction may also restart services or require a later reboot; follow distribution guidance for the affected packages.

## Exercises

1. Search for `tree` and inspect its metadata without installing it.
2. Explain the difference between refreshing metadata and upgrading packages.
3. Preview an installation using your distribution's example above.
4. Optional: install `tree`, verify it, then remove it only if it was installed for this lesson.

<details>
<summary>Sample solution</summary>

Use `apt show tree` or `dnf info tree` for inspection. Metadata refresh changes the local catalog; an upgrade changes installed software. Use `apt-get --simulate install tree` or `sudo dnf --assumeno install tree` to inspect a plan. For a completed optional installation, `tree --version` confirms the command runs, and `dpkg -l tree` or `rpm -q tree` confirms package state.

</details>

## References

- [Debian manual: apt](https://manpages.debian.org/trixie/apt/apt.8.en.html)
- [Debian manual: apt-get and simulation](https://manpages.debian.org/trixie/apt/apt-get.8.en.html)
- [DNF4 command reference](https://dnf.readthedocs.io/en/latest/command_ref.html)
- [DNF5 installation command](https://dnf5.readthedocs.io/en/latest/commands/install.8.html)
- [DNF5 upgrade command](https://dnf5.readthedocs.io/en/latest/commands/upgrade.8.html)
- [DNF5 available-upgrade check](https://dnf5.readthedocs.io/en/latest/commands/check-upgrade.8.html)
- [DNF5 removal command](https://dnf5.readthedocs.io/en/latest/commands/remove.8.html)
