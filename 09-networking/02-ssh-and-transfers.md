# SSH and File Transfers

## Objectives and prerequisites

You will connect securely to an authorized host, understand SSH keys, and copy practice files. Complete [Network diagnostics](01-network-diagnostics.md) and the permissions lesson first. Remote examples require an OpenSSH client, a reachable SSH server, and an account on that server. The server may be a second training VM.

**Replace `learner` and `server.example.test` with your own authorized account and hostname.** These are placeholders, not a reachable training service. Do not put angle-bracket placeholders directly into shell commands: Bash can interpret them as redirection.

## 1. Connect with SSH and verify the host

```bash
ssh learner@server.example.test
```

SSH encrypts the connection and authenticates both the server and your account. On a first connection, the client may show a host-key fingerprint. Compare it with the fingerprint supplied by the server administrator or obtained through a trusted console. Accept it only after verification. A fingerprint obtained from the same unverified network connection does not independently establish the server's identity.

The client records trusted host keys in `~/.ssh/known_hosts`. A later changed-key warning can reflect a legitimate rebuild or an unexpected server. Investigate and verify the replacement key before changing the stored record.

After logging in, commands run on the **remote machine**:

```bash
hostname
whoami
pwd
exit
```

`exit` ends the remote shell and returns to your local one. If the administrator specifies another port, use lowercase `-p` with SSH:

```bash
ssh -p 2222 learner@server.example.test
```

Port 2222 is only an example. Use the configured port, not a guess. Carry a nondefault port through the later key-installation and transfer examples as well:

| Tool | Port option | Example option |
| --- | --- | --- |
| `ssh` | Lowercase `-p` | `ssh -p 2222 ...` |
| `ssh-copy-id` | Lowercase `-p` | `ssh-copy-id -p 2222 ...` |
| `scp` | Uppercase `-P` | `scp -P 2222 ...` |
| `sftp` | Uppercase `-P` | `sftp -P 2222 ...` |

The `...` entries illustrate option placement; use the complete command and actual destination from the relevant example.

## 2. Understand public and private keys

A key pair contains a **private key**, which remains with you, and a **public key**, which can be installed for your remote account. A passphrase protects the stored private key; it is different from the remote account's password.

Optional local exercise: create a dedicated learning key without replacing an existing key:

```bash
mkdir -p "$HOME/.ssh"
chmod 700 "$HOME/.ssh"
if test -e "$HOME/.ssh/id_ed25519_linux_basics" || \
   test -e "$HOME/.ssh/id_ed25519_linux_basics.pub"; then
  printf '%s\n' 'A learning key already exists; keep it or choose another filename.'
else
  ssh-keygen -t ed25519 -f "$HOME/.ssh/id_ed25519_linux_basics" -C 'linux-basics-lab'
fi
```

Choose a passphrase when prompted. The `.pub` file is public; the file without `.pub` is private. Do not upload the private key to this repository, paste it into a ticket, or send it to the server administrator. Some environments enforce specific cryptographic policies; use a policy-approved key type if Ed25519 is unavailable.

Display the public key's fingerprint:

```bash
ssh-keygen -lf "$HOME/.ssh/id_ed25519_linux_basics.pub"
```

When `ssh-copy-id` is installed and you already have an approved way to authenticate to the remote account, this optional command installs the specified public key there:

```bash
ssh-copy-id -i "$HOME/.ssh/id_ed25519_linux_basics.pub" learner@server.example.test
```

This changes the remote account's authorized keys. On managed machines, follow the administrator's key-enrollment process instead. Connect explicitly using the dedicated key:

```bash
ssh -i "$HOME/.ssh/id_ed25519_linux_basics" learner@server.example.test
```

Because this is a custom filename, it is not automatically one of the usual default identity files. Add `-i` to later `ssh`, `scp`, or `sftp` commands when using this key, or use your existing approved authentication method.

## 3. Copy a file with `scp`

Create a local file:

```bash
mkdir -p "$HOME/linux-basics-lab/network"
cd "$HOME/linux-basics-lab/network" || exit
printf '%s\n' 'SSH transfer practice' > note.txt
```

The next commands are **optional remote lab operations**. They create a directory in the remote account's home, upload a file, and download it to a different local name:

```bash
ssh learner@server.example.test 'mkdir -p linux-basics-upload'
scp note.txt learner@server.example.test:linux-basics-upload/note.txt
scp learner@server.example.test:linux-basics-upload/note.txt received-note.txt
diff -u note.txt received-note.txt
```

`user@host:path` identifies a remote location. In these examples, the remote path is relative to the remote user's home directory. Copying can overwrite an existing file at the destination, so inspect the target name before transferring. A quiet `diff` with status `0` means the two local files match.

`scp` uses uppercase `-P` for a non-default port, unlike `ssh -p`. Modern OpenSSH `scp` uses SFTP for transfer; behavior of older clients or explicitly selected legacy mode can differ.

## 4. Transfer interactively with SFTP

From the practice directory, connect:

```bash
sftp learner@server.example.test
```

Enter the following **inside the SFTP session**, not in Bash:

```text
pwd
lpwd
ls
put note.txt linux-basics-upload/note-sftp.txt
get linux-basics-upload/note-sftp.txt received-sftp.txt
bye
```

`pwd` shows the remote working directory; `lpwd` shows the local one. `put` uploads and `get` downloads. This exercise assumes the remote practice directory was created above. Use `help` inside SFTP to inspect its commands.

## 5. Optional local directory copy with `rsync`

If `rsync` is installed, you can practice without a remote server:

```bash
mkdir -p "$HOME/linux-basics-lab/network/source" "$HOME/linux-basics-lab/network/copy"
printf '%s\n' 'Directory transfer practice' > "$HOME/linux-basics-lab/network/source/report.txt"
rsync -rtv --dry-run "$HOME/linux-basics-lab/network/source/" "$HOME/linux-basics-lab/network/copy/"
```

`-r` copies recursively, `-t` preserves modification times, and `-v` describes the work. `--dry-run` previews changes. After reviewing the source and destination, apply the copy:

```bash
rsync -rtv "$HOME/linux-basics-lab/network/source/" "$HOME/linux-basics-lab/network/copy/"
```

The source's trailing slash means copy its **contents** into the destination. Without the slash, rsync can place the source directory itself under an existing destination directory. These commands do not delete extra destination files. They also do not preserve every possible metadata type and are not a complete backup policy.

## Common mistakes

| Mistake | Correction |
| --- | --- |
| Accepting a host-key warning without checking it | Verify the fingerprint through a trusted channel. |
| Sharing the private key instead of the `.pub` file | Keep the private file local and protected. |
| Mixing local and remote paths | Check `hostname`, `pwd`, and the `user@host:` prefix. |
| Reversing source and destination | Read the command aloud before copying and use a dry run where available. |
| Expecting a custom key filename to be discovered automatically | Specify it with `-i` or an approved client configuration. |

## Practice

1. Explain where the private and public key files belong.
2. If you have a training server, upload and download `note.txt`, then compare the files.
3. Preview the local rsync exercise and explain the source's trailing slash.
4. Describe what you would do if a previously trusted server's host key changed.

<details>
<summary>Sample solution</summary>

The private key remains on the client; the public key is enrolled for the server account. Use `diff -u note.txt received-note.txt` to compare the transferred copy. A trailing slash on `source/` copies its contents. For a changed host key, confirm the server's identity and the change with its administrator or trusted console before updating trust. The remote exercise is optional if no authorized server is available.

</details>

## References

- OpenSSH manuals: [ssh](https://man.openbsd.org/ssh), [ssh-keygen](https://man.openbsd.org/ssh-keygen), [scp](https://man.openbsd.org/scp), and [sftp](https://man.openbsd.org/sftp).
- [Ubuntu Server: OpenSSH and key authentication](https://documentation.ubuntu.com/server/how-to/security/openssh-server/).
- [rsync official manual](https://download.samba.org/pub/rsync/rsync.1).
