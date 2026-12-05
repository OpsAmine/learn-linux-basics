# Packages and Repositories

## Objectives and prerequisites

Understand how a distribution supplies software, identify the tools available on your machine, and inspect installed packages. You need a terminal and basic familiarity with files and permissions. All commands in this lesson query information; some repository queries may access the network or refresh a user cache.

## 1. What a package contains

A software package contains files together with metadata such as a name, version, architecture, dependencies, and installation instructions. A dependency is another package needed for the software to work.

A **repository** is a configured software source. Its metadata tells the package manager which packages and versions it offers. The package manager combines that information with its local database of installed packages to calculate a **transaction**: the complete set of changes needed for a requested operation.

For example, installing one utility may also install a supporting library. Removing a library may affect several applications. Read the complete proposed transaction, not only the package named in your command.

## 2. Identify the package system

```bash
cat /etc/os-release
command -v apt
command -v dnf
command -v dpkg
command -v rpm
```

An absent command normally produces no path and returns a nonzero status. Read `/etc/os-release` first; the presence of a particular executable alone does not prove which package manager owns the base operating system.

| Distribution family | Common package format | Dependency-aware manager | Lower-level package tool |
| --- | --- | --- | --- |
| Debian, Ubuntu | `.deb` | APT | `dpkg` |
| Fedora, RHEL-family systems | `.rpm` | DNF | `rpm` |

Other distributions use different tools, such as `zypper`, `pacman`, or `apk`. Their commands are outside this chapter. Do not install another family's package manager to make a tutorial command work.

Run only the relevant version check:

```bash
apt --version
```

Or, on a DNF system:

```bash
dnf --version
```

The `dnf` command can refer to DNF4 or DNF5, depending on the distribution and release. Basic operations are similar, but some subcommands and options differ. Match the local help to the installed version.

## 3. Inspect packages on Debian and Ubuntu

```bash
dpkg -l bash
dpkg -L bash
```

`-l` displays package state and version. A leading `ii` normally means the package is selected for installation and is installed. Other state combinations have different meanings; consult the legend in the output and `man dpkg-query`.

`-L` lists paths recorded for the installed package. It does not list every user-created file that the application might later produce.

Find the package associated with your Bash executable:

```bash
command -v bash
dpkg -S "$(command -v bash)"
```

`-S` searches recorded package paths. On systems where `/bin` links to `/usr/bin`, a path alias may not match the spelling recorded in the database. If the lookup fails, inspect `dpkg -L bash` and search using the recorded executable path. A failed lookup can also mean a file was installed outside the package manager.

## 4. Inspect packages on Fedora and RHEL-family systems

```bash
rpm -q bash
rpm -ql bash
rpm -qf "$(command -v bash)"
```

Here, `-q` queries an installed package, `-ql` lists its recorded files, and `-qf` finds the owner package for a file path. These queries do not install or remove anything.

Use APT or DNF for routine installation because these managers resolve dependencies using configured repositories. Direct installation with `dpkg` or `rpm` has a different scope and is not the normal first step for a beginner.

## 5. Understand repository trust

Package repositories are part of your machine's trust configuration. APT checks signed repository metadata and package checksums through that metadata. RPM-based distributions commonly verify package signatures using keys configured by the distribution; repository-metadata checks are separately configurable.

A valid signature helps establish that content matches a trusted publisher's release. It does not independently prove that the software is harmless. Adding a third-party repository means accepting another supplier of software that may run with administrator privileges during installation.

Start with your distribution's configured repositories. If a package is unavailable, check its documented name and supported distribution release before adding a new source. Do not bypass signature errors or execute downloaded installer scripts blindly as root.

Typical configuration locations include:

| Family | Common configuration locations |
| --- | --- |
| APT | `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`; entries may use `.list` or `.sources` files. |
| DNF | `/etc/dnf/dnf.conf` and repository definitions commonly under `/etc/yum.repos.d/`. |

This lesson does not require editing these files. Distribution defaults and enterprise repository policies take precedence over generic examples.

## Common mistakes

| Mistake | Better approach |
| --- | --- |
| Downloading the first `.deb` or `.rpm` found online. | Check the publisher, distribution release, architecture, and installation instructions. |
| Assuming newer upstream versions are always required. | Check the distribution's maintenance policy; fixes may be backported. |
| Deleting an application binary manually to uninstall it. | Use the package manager so its database stays consistent. |
| Treating Python packages as operating-system packages. | Keep language-specific tools and their environments distinct from system packages. |

## Exercises

1. Identify your distribution and relevant package tools.
2. Query the installed version of Bash.
3. List the files supplied by the Bash package.
4. Explain what you would verify before adding a third-party repository.

<details>
<summary>Sample solution</summary>

Start with `cat /etc/os-release`. On Debian/Ubuntu, use `dpkg -l bash` and `dpkg -L bash`. On an RPM system, use `rpm -q bash` and `rpm -ql bash`. Before adding a repository, check its publisher, supported release, signature-key instructions, package scope, and your organization's policy.

</details>

## References

- [Debian manual: dpkg](https://manpages.debian.org/trixie/dpkg/dpkg.1.en.html)
- [Debian manual: dpkg-query](https://manpages.debian.org/trixie/dpkg/dpkg-query.1.en.html)
- [Debian manual: APT archive authentication](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html)
- [RPM project: rpm manual](https://rpm.org/docs/6.0.x/man/rpm.8)
- [DNF5 configuration reference](https://dnf5.readthedocs.io/en/latest/dnf5.conf.5.html)
