# linux-cloud-server

My first Linux server, built session by session to learn Linux and networking by doing.

I am a student in Kathmandu working toward entry-level cloud/DevOps roles. Instead of only reading about servers, I run a real one: **Ubuntu Server 26.04.1 LTS** in a **Hyper-V** virtual machine on my own laptop, administered over **SSH**. The goal is a personal status page served by Nginx, with a Bash health script, firewall rules, and troubleshooting notes — then the same build moved to AWS.

## Progress

- [x] **Session 1 — Build the server** (26 Dec 2026): Hyper-V VM `ayeal-server` (Generation 2, 2 vCPUs, dynamic memory, 25 GB disk), Ubuntu installed with OpenSSH, first SSH login from Windows PowerShell.
- [x] **Session 2 — See the network** (27 Dec 2026): interfaces, routes, gateway, and layer-by-layer connectivity tests (gateway → raw IP → DNS → HTTP); listening ports inspected.
- [ ] **Session 3 — Nginx**: serve my own page on port 80 and read the access log.
- [ ] **Session 4 — Health page**: Bash script + cron updating a status page every 5 minutes.
- [ ] **Session 5 — Secure, break, fix**: `ufw` firewall, deliberate failures, troubleshooting table.
- [ ] **Session 6 — Polish**: rebuild steps, diagram, screenshots, interview explanation.

## What I have learned so far

- Only one hypervisor can own the CPU virtualisation features — VirtualBox crawled while the Windows hypervisor was in charge, so I built the VM in Hyper-V instead of disabling Windows security.
- Dynamic memory: reserve little, burst when needed — the same idea as burstable cloud instances.
- DHCP addresses change: my server was `172.20.9.239` one day and `172.29.40.233/20` the next. Find the current address before assuming anything is broken.
- Diagnose in layers: gateway, then raw IP, then DNS, then HTTP. The first test that fails tells you which layer broke. `curl` is the smoke test; the layer tests are the diagnosis.
- A service bound to `127.0.0.1` is local-only; `0.0.0.0` means every interface. That difference matters for security.

Session-by-session detail is in [LEARNING_LOG.md](LEARNING_LOG.md).
