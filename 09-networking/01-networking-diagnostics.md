# Network Diagnostics

## Objectives and prerequisites

You will inspect addresses, routes, name resolution, and listening ports, then test an HTTP service. You need terminal basics. The main tools are `ip` and `ss` from iproute2, `ping` from iputils, `getent`, and optional `curl`. Minimal systems may need packages from their configured repositories.

All diagnostic examples leave network configuration unchanged. Internet examples require an available connection; the loopback lab works locally with Python 3 and `curl` installed.

## 1. Identify interfaces and addresses

```bash
ip -brief link
ip -brief address
```

An interface can be a physical network adapter, a virtual adapter, or loopback (`lo`). An IP address identifies an interface within an IP network. A prefix such as `/24` expresses the network-prefix length; it is not a port number.

Interface names vary, such as `enp0s3`, `ens18`, or `eth0`. Do not assume a machine has `eth0`. An interface showing `UP` is a useful observation, but it does not alone prove that a remote service is reachable.

## 2. Inspect routing

```bash
ip route
ip -6 route
ip route get 192.0.2.10
```

The first two commands show IPv4 and IPv6 routes. A default route is used when no more-specific route matches. `ip route get` asks the kernel how it would route traffic to one destination; it does not contact that destination.

`192.0.2.10` is a documentation address, so do not expect a server there. Inspect the reported interface, gateway if present, and source address. A “network unreachable” result indicates no usable route was found in that environment. Multiple default routes, policy routing, and VPNs can require deeper investigation beyond this introductory view.

## 3. Test reachability and name resolution separately

```bash
ping -c 4 127.0.0.1
getent ahosts example.com
```

The ping sends four ICMP echo requests to your own loopback address. It tests the local IP stack, not your internet connection. For a remote test, use the address of a gateway or host you are permitted to contact.

`getent ahosts` uses the system's configured name-service mechanisms, which may include DNS and `/etc/hosts`. It is therefore useful for checking how many local applications resolve a name. Repeated addresses can appear because multiple socket types are reported.

On a system using systemd-resolved, these optional commands provide resolver detail:

```bash
resolvectl status
resolvectl query example.com
```

They are not universal Linux commands. `dig example.com`, when installed, queries DNS more directly and may differ from the application's configured name-service path.

An unanswered ping can result from ICMP filtering even when HTTPS works. A successful ping does not prove that a web server or SSH daemon is healthy. Check the protocol you actually need.

## 4. Inspect local sockets

```bash
ss -lnt
ss -lnu
ss -lntp
```

`-l` selects listening/bound sockets, `-n` keeps addresses and ports numeric, `-t` selects TCP, and `-u` selects UDP. UDP has no TCP-style connection handshake; its bound sockets are still useful to inspect. `-p` requests process information, although your permissions may hide details for other users' processes.

| Local address | Interpretation |
| --- | --- |
| `127.0.0.1:8000` | An IPv4 listener reachable through loopback in this network environment. |
| `0.0.0.0:8000` | An IPv4 wildcard listener that accepts connections addressed to local IPv4 interfaces. |
| `[::1]:8000` | An IPv6 loopback listener. |
| `[::]:8000` | An IPv6 wildcard listener; IPv4 acceptance depends on socket and system settings. |

A wildcard listener does not guarantee reachability from another machine. Routing, firewall rules, virtual-network configuration, and the application can still affect access. Use an actual host address when connecting; `0.0.0.0` is a binding convention, not a remote server address to distribute to clients.

If investigating an authorized machine's firewall, use the tool actually configured there. For example, `sudo ufw status verbose` inspects UFW, while `sudo firewall-cmd --list-all` inspects the default firewalld zone. Other active zones or filtering layers may also matter. Neither tool is guaranteed to be installed.

## 5. Test the application with `curl`

```bash
curl --head --connect-timeout 5 --max-time 15 https://example.com
```

This sends an HTTP HEAD request and prints response headers. The time limits prevent an indefinite wait. A response such as `200`, a redirect, or an HTTP error is application-level evidence; some servers do not support HEAD in the same way as GET.

To retrieve a page into the lab directory:

```bash
mkdir -p "$HOME/linux-basics-lab/network"
curl --fail --silent --show-error --max-time 15 \
  --output "$HOME/linux-basics-lab/network/example.html" \
  https://example.com
```

`--fail` reports HTTP error responses as command failures, while `--show-error` keeps diagnostic messages visible with `--silent`. A repeated download can replace that output file. For a certificate error, investigate the hostname, system time, trust store, and server certificate instead of disabling verification.

## 6. Local hands-on lab

With Python 3 installed, create a harmless page and start a server bound only to loopback:

```bash
mkdir -p "$HOME/linux-basics-lab/network/http"
printf '%s\n' 'Linux networking lab' > "$HOME/linux-basics-lab/network/http/index.html"
python3 -m http.server 8000 --bind 127.0.0.1 \
  --directory "$HOME/linux-basics-lab/network/http"
```

Leave that terminal open. In a second terminal in the **same machine or VM**, run:

```bash
ss -lnt 'sport = :8000'
curl --fail --max-time 5 http://127.0.0.1:8000/
```

Expect the page text. Return to the server terminal and press **Ctrl+C** to stop it. If port 8000 is already occupied, use an unused port consistently rather than stopping the existing service. Python's simple server is a learning tool, not a production web deployment.

## Common mistakes

| Symptom or mistake | First check |
| --- | --- |
| Name cannot be resolved | Spelling and the system's resolver configuration. |
| Connection refused | Destination address/port and whether a service is listening. |
| Connection times out | Route, filtering, server availability, and configured timeout. |
| Local test works, remote test fails | Binding address, VM networking, routing, and firewalls. |
| Only ping was tested | Also test the actual application protocol. |

These are starting points, not proof of a single cause.

## Practice

1. List your addresses and default route.
2. Resolve `example.com` if internet access is available.
3. Complete the local HTTP lab and locate its listening socket.
4. Stop the lab server, retry `curl`, and explain the changed result.

<details>
<summary>Sample solution</summary>

```bash
ip -brief address
ip route show default
getent ahosts example.com
ss -lnt 'sport = :8000'
curl --fail --max-time 5 http://127.0.0.1:8000/
```

While the lab server runs, the page should be returned. After stopping it, a new connection normally fails because no process is listening on that loopback port. A different result means another listener or environmental condition needs inspection.

</details>

## References

- Upstream iproute2 manuals: [ip](https://man7.org/linux/man-pages/man8/ip.8.html) and [ss](https://man7.org/linux/man-pages/man8/ss.8.html).
- [iputils ping manual](https://man7.org/linux/man-pages/man8/ping.8.html).
- [GNU C Library getent manual page](https://man7.org/linux/man-pages/man1/getent.1.html).
- [curl command-line manual](https://curl.se/docs/manpage.html).
- [Python http.server documentation](https://docs.python.org/3/library/http.server.html).
