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

## Session 3 — Nginx: my own page on port 80 (29 Dec 2026)

- **What I did:** Found the VM's fresh DHCP address with `hostname -I`, SSHed in, ran `sudo apt update` and `sudo apt upgrade -y` (clearing about 60 pending updates), then `sudo apt install nginx -y` (Nginx 1.28.3 from the Nepal Ubuntu mirror). Verified with `systemctl status nginx` (active, running, enabled on boot) and `ss -tlnp` (port 80 now listening next to SSH's 22). Tested two ways: `curl -I http://localhost` returned 200 (Nginx alone, loopback), and the laptop browser loaded the Welcome page at the VM's address (Nginx plus network path). Backed up the default page, wrote my own `index.html` in nano (needed `sudo` because `/var/www/html` belongs to root), refreshed to see my page, and watched my own visits land in `/var/log/nginx/access.log` with `tail -f`.
- **One command I understand now:** `tail -f` — follow a log live; the access log is the bell over the shop door.
- **One thing still confusing:** My phone on home Wi-Fi still cannot reach the page, because the VM sits behind Hyper-V NAT on my laptop and there is no route in from the Wi-Fi — laptop-browser success is the honest finish line for now.
