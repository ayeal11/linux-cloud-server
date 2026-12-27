# Learning log

One entry per session: what I did, one command I understand now, one thing still confusing.

## Session 1 — Build the server (26 Dec 2026)

- **What I did:** Planned a beginner-friendly first project (Ubuntu/Nginx status page over SSH). I have no card for AWS yet, so the server runs as a VM on my own laptop. A VirtualBox VM booted extremely slowly because the Windows hypervisor already owned AMD-V, so I enabled Hyper-V and built `ayeal-server` there instead: Generation 2, 2 vCPUs, dynamic memory (1024–3072 MB, after a fixed 3 GB reservation failed for lack of free RAM), 25 GB disk, Default Switch NAT, Secure Boot template set to Microsoft UEFI Certificate Authority. Installed Ubuntu Server 26.04.1 LTS with OpenSSH, then SSHed in from Windows PowerShell to `172.20.9.239`.
- **One thing I understand now:** Only one hypervisor can own the CPU virtualisation features, so VirtualBox crawled while Windows' hypervisor was in charge — and Hyper-V flew. Also: the SSH fingerprint question is the server proving its identity.
- **One thing still confusing:** How the VM's private 172.20.x.x address relates to my home Wi-Fi, and why my phone cannot reach it.

## Session 2 — See the network from inside (27 Dec 2026)

- **What I did:** Started the VM and found its address had changed to `172.29.40.233/20` (DHCP). SSHed in with the new address, inspected interfaces with `ip a` (loopback `lo`, `eth0` up and dynamic), found the default gateway `172.29.32.1` with `ip route`, then tested in layers: `ping` gateway (0.3 ms — it is software inside my laptop, and TTL 128 gives away that it answers like Windows), `ping 1.1.1.1` (~16 ms, routing + NAT), `getent hosts github.com` (DNS), `curl -I https://youtube.com` (full stack: DNS, TCP 443, TLS, HTTP — got a 301 redirect to www). Finally `ss -tlnp`: SSH listening on port 22 on all interfaces, a local DNS stub on 127.0.0.53:53, nothing on port 80 yet.
- **One command I understand now:** `ip route` — the `default via` line is where all non-local traffic goes first.
- **One thing still confusing:** What NAT actually rewrites, and how to let my phone reach the page in Session 3 without exposing the server.
