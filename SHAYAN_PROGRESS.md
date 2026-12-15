# Shayan's 90 Days of Cybersecurity Progress

> **Rules:** Items are only marked `[x]` after completing the hands-on tasks and confirming them. Personal practical sessions are tracked separately from the upstream challenge's multi-day video playlists so nothing is marked complete prematurely.

**Personal Day 1 Status:** Day 1: Networking Fundamentals — **COMPLETED** (16/16 Activities)
**Personal Day 2 Status:** Day 2: IPv4 Addressing, Subnetting, Network Discovery & Local Service Exposure — **COMPLETED & CLOSED** (13/13 Activities)
**Personal Day 3 Status:** Day 3: CompTIA Network+ N10-009 — OSI Model, Networking Devices & Networking Functions — **COMPLETED** (Theory Study, Career Mapping, Conceptual Automation Example & Quiz: `4/5` — `80%`)
**Original Challenge (`Day 1-7: Network+`) Status:** **IN PROGRESS** (Day 3 covered Professor Messer N10-009 OSI Model, Networking Devices & Functions; remaining playlist videos & exercises remain)
**Started:** 2026-12-04
**Last Updated:** 2026-12-15
**Completed Activities (Day 1):** 16
**Completed Activities (Day 2):** 13
**Completed Assessment (Day 3):** 5-question Network+ quiz (`4/5` — `80%`)
**Tools Used (Day 1):** Kali Linux, terminal, `ping`, `traceroute`, Wireshark
**Tools Used (Day 2):** Kali Linux, `ipcalc`, `nmap`, `ip`, `ss`, `systemctl`, Wireshark
**Study Resource (Day 3):** Professor Messer — CompTIA Network+ N10-009 Playlist (theory & quiz; no new terminal labs executed)

---

## Day 1: Networking Fundamentals — COMPLETED (Personal Practical Session)

Detailed notes: [`my-notes/day-01-networking-fundamentals.md`](my-notes/day-01-networking-fundamentals.md)

### Completed Learning Activities (16/16)
- [x] 1. `ip addr` — Network interfaces (`lo`, `wlan0`, `docker0`), IP addresses, and MAC addresses.
- [x] 2. `ping -c 4 127.0.0.1` — Loopback and ICMP (0% loss, avg `0.040 ms`, TTL `64`).
- [x] 3. `ip -s link` — RX/TX statistics, packets, bytes, errors, and drops.
- [x] 4. `ip route` — Routing table, default gateway, and subnets.
- [x] 5. `ping -c 4 <GATEWAY_IP>` — Router connectivity (0% loss, avg `2.565 ms`, TTL `64`).
- [x] 6. `ping -c 4 8.8.8.8` — External IP connectivity (0% loss, avg `40.107 ms`, TTL `115`).
- [x] 7. `getent hosts google.com` — DNS resolution (returned IPv6 `2a00:1450:4019:810::200e`).
- [x] 8. `getent ahostsv4 google.com` — IPv4 DNS resolution (`142.250.202.142`, socket types `STREAM`/`DGRAM`/`RAW`).
- [x] 9. `cat /etc/resolv.conf` — DNS resolver configuration (NetworkManager-generated config pointing to `<GATEWAY_IP>`).
- [x] 10. `which traceroute` — Checking `traceroute` installation (`/usr/sbin/traceroute`).
- [x] 11. `traceroute -4 -m 12 -w 2 8.8.8.8` — Network path analysis (reached `dns.google` at hop 9).
- [x] 12. `ip neigh` — ARP neighbor table (confirmed gateway `<GATEWAY_IP>` mapped to router MAC `<ROUTER_MAC>` via `lladdr`).
- [x] 13. ARP neighbor states — `REACHABLE`, `STALE`, `DELAY`, `PROBE`, and `FAILED`.
- [x] 14. Wireshark ARP Request analysis — Verified broadcast Request (`Opcode: Request`, Sender IP `<LOCAL_HOST_IP>`, Target IP `<GATEWAY_IP>`).
- [x] 15. Wireshark ARP Reply analysis — Verified unicast Reply (`Opcode: Reply`, Sender IP `<GATEWAY_IP>`, Sender MAC `<ROUTER_MAC>`, Target IP `<LOCAL_HOST_IP>`).
- [x] 16. Day 1 networking and ARP knowledge assessment — ARP assessment score `3/3` (ARP gateway MAC after revision, ARP broadcast, `lladdr` meaning, ARP spoofing purpose, and DNS domain-to-IP all correct).

### Key Concepts Learned (Day 1)
- OSI 7-layer model & TCP/IP 4-layer model
- IPv4 (Layer 3) vs. MAC (`lladdr`, Layer 2) addresses
- Private (RFC 1918) vs. public IP addresses & loopback (`127.0.0.1`)
- Default gateway, subnets, and kernel routing (`ip route`)
- ICMP and `ping` (RTT, TTL, sequence numbers)
- DNS resolution (`/etc/resolv.conf`, IPv4 vs. IPv6 lookups)
- Traceroute, TTL expiration, and network hops
- ARP neighbor discovery, neighbor states (`REACHABLE`, `STALE`, `DELAY`, `PROBE`, `FAILED`), and ARP spoofing / MITM risk
- DNS vs. ARP vs. Routing responsibilities
- Wireshark packet inspection for ARP Requests and Replies

### Practical Tools Used (Day 1)
- Kali Linux
- Terminal (`ip`, `getent`, `cat`, `which`)
- `ping`
- `traceroute`
- Wireshark

### Pending Original Challenge Requirements (`Day 1-7: Network+`)
- [ ] Watch videos from Professor Messer's N10-009 Playlist (listed in `README.md` and `learn.md`).
- [ ] Complete any remaining related practice questions or exercises from the original `Day 1-7: Network+` challenge section.

---

## Day 2: IPv4 Addressing, Subnetting, Network Discovery & Local Service Exposure — COMPLETED & CLOSED (Personal Practical Session)

Detailed notes: [`my-notes/day-02-ipv4-subnetting-network-discovery.md`](my-notes/day-02-ipv4-subnetting-network-discovery.md)

### Completed Learning Activities (13/13)
- [x] 1. IPv4 addressing theory — 32-bit structure, public vs. private IP ranges (RFC 1918), APIPA (`169.254.0.0/16`), and cloud metadata IP concepts (`169.254.169.254`).
- [x] 2. CIDR & subnetting theory — CIDR notation, subnet masks, network address, broadcast address, first/last usable hosts, and usable host formula.
- [x] 3. `ipcalc 192.168.10.75/26` — Network `192.168.10.64/26`, range `192.168.10.65 - 192.168.10.126`, broadcast `192.168.10.127`, `62` usable hosts.
- [x] 4. `ipcalc 10.10.20.130/25` — Network `10.10.20.128/25`, range `10.10.20.129 - 10.10.20.254`, broadcast `10.10.20.255`, `126` usable hosts.
- [x] 5. `ipcalc 172.17.0.1/16` — Network `172.17.0.0/16`, range `172.17.0.1 - 172.17.255.254`, broadcast `172.17.255.255`, `65,534` usable hosts.
- [x] 6. Manual subnetting exercise (`192.168.1.100/26`) — Network `192.168.1.64`, broadcast `192.168.1.127`, `62` usable hosts.
- [x] 7. `nmap -sn <LOCAL_SUBNET>/24` — LAN host discovery identifying 6 active devices (local router `<GATEWAY_IP>`, 4 LAN clients, and Kali host `<LOCAL_HOST_IP>`; illustrative anonymized example subnet: `192.168.50.0/24`).
- [x] 8. `ip neigh`, `ip neigh show <GATEWAY_IP>`, & Wireshark `arp` filter — Confirmed router MAC `<ROUTER_MAC>` and observed live ARP requests and replies.
- [x] 9. TCP & UDP fundamentals — Connection-oriented vs. connectionless communication, TCP reliability, UDP characteristics, and common ports (`21` FTP, `22` SSH, `53` DNS, `80` HTTP, `443` HTTPS, `631` IPP).
- [x] 10. `sudo nmap -sV 127.0.0.1` — Local service/version scan identifying `631/tcp` open (`IPP`, `CUPS 2.4`).
- [x] 11. `systemctl status cups` — Verified CUPS Scheduler active and running with printing processes (`cupsd`, `foo2zjs`, Ghostscript).
- [x] 12. `sudo ss -lntp` — Verified all listed listening TCP sockets (Antigravity internal services, language servers, and CUPS on `127.0.0.1:631` / `[::1]:631`) were bound to loopback.
- [x] 13. Localhost vs. LAN exposure check (`sudo nmap -sT -p 631 127.0.0.1` OPEN vs. `sudo nmap -sT -p 631 <LOCAL_HOST_IP>` CLOSED) — Demonstrated loopback-only vs. network-exposed services.

### Key Concepts Learned (Day 2)
- IPv4 address structure, public vs. RFC 1918 private ranges, APIPA, and cloud metadata IP (`169.254.169.254`)
- CIDR notation, subnet masks, network/broadcast addresses, and usable host calculations
- Subnet calculation with `ipcalc` and manual subnetting
- LAN host discovery (`nmap -sn`) and ARP cache / Wireshark verification
- TCP reliability vs. UDP speed/connectionless behavior and common service ports (`21`, `22`, `53`, `80`, `443`, `631`)
- Local service enumeration (`nmap -sV`), systemd process verification (`systemctl status`), and socket binding inspection (`ss -lntp`)
- Loopback (`127.0.0.1` / `[::1]`) vs. LAN interface (`<LOCAL_HOST_IP>`) service exposure

### Practical Tools Used (Day 2)
- Kali Linux
- `ipcalc`
- `nmap` (`-sn`, `-sV`, `-sT -p 631`)
- `ip` (`ip neigh`, `ip neigh show`)
- `ss` (`sudo ss -lntp`)
- `systemctl` (`systemctl status cups`)
- Wireshark (`arp` display filter)

---

## Day 3: CompTIA Network+ N10-009 — OSI Model, Networking Devices & Networking Functions — COMPLETED

Detailed notes: [`my-notes/day-03-osi-model-networking-devices-functions.md`](my-notes/day-03-osi-model-networking-devices-functions.md)

### Completed Learning Activities
- [x] 1. **OSI Model (7 Layers)** — Studied all 7 layers (Physical through Application) and their core responsibilities via Professor Messer's Network+ N10-009 playlist.
- [x] 2. **Networking Devices** — Studied Router (Layer 3 routing between IP networks), Switch (Layer 2 MAC frame forwarding on a LAN), Firewall (traffic filtering/monitoring), and Wireless Access Point / AP (bridging Wi-Fi clients onto the wired LAN).
- [x] 3. **Networking Functions** — Studied VPN, DNS, DHCP, NAT, QoS, and CDN.
- [x] 4. **Security Automation Engineer Career Relevance** — Mapped all 10 topics to SOC Analyst work, network security, Wireshark analysis, Nmap, Wazuh, and Python security automation.
- [x] 5. **Conceptual Security Automation Design** — Documented how networking fundamentals support a Python-based firewall log monitoring and alerting script (identifying suspicious source IPs, detecting repeated connection attempts, and generating alerts).
- [x] 6. **Day 3 Quiz (`4/5` — `80%`)** — Answered 4 of 5 questions correctly (Nmap Layer 4 Transport, Switch MAC forwarding, Router IP forwarding, Switch routing False); reviewed Question 5 mistake (**NAT** translates network addresses and does not resolve domain names—**DNS** resolves domain names, **DHCP** assigns IP configuration).

### Key Concepts Learned (Day 3)
- OSI 7-layer model responsibilities and layer-by-layer troubleshooting/triage
- Layer 2 switching (MAC addresses) vs. Layer 3 routing (IP networks)
- Firewalls (allow/deny filtering and logging) and Wireless Access Points (APs)
- VPN (encrypted remote connectivity), DNS (name-to-IP resolution), DHCP (automatic IP configuration), NAT (private-to-public IP translation), QoS (traffic prioritization), and CDN (distributed web edge caching/protection)
- Applying networking fundamentals to SOC analysis, Wireshark, Nmap, Wazuh, and Python security automation

### Learning Resource & Referenced Tooling (Day 3)
- Professor Messer — [CompTIA Network+ N10-009 Playlist](https://www.youtube.com/playlist?list=PLG49S3nxzAnl_tQe3kvnmeMid0mjF8Le8)
- Conceptual career/tooling mapping: Wireshark, Nmap, Wazuh, Python

---

## Daily Updates Log

### 2026-12-15 — Day 3 (Completed)
- Studied **CompTIA Network+ N10-009** topics from Professor Messer's playlist covering the **7-layer OSI Model**, **Networking Devices** (Router, Switch, Firewall, Wireless Access Point), and **Networking Functions** (VPN, DNS, DHCP, NAT, QoS, CDN).
- Mapped every topic to my **Security Automation Engineer** career path across SOC Analyst workflows, network security, Wireshark, Nmap, Wazuh, and Python security automation, and documented a conceptual Python firewall log monitoring and alerting example.
- Completed the 5-question Day 3 quiz with a score of **4/5 (80%)**, documenting and clarifying the Question 5 misconception (NAT translates IP addresses; DNS resolves domain names to IP addresses; DHCP assigns IP configuration automatically).
- Created [`my-notes/day-03-osi-model-networking-devices-functions.md`](my-notes/day-03-osi-model-networking-devices-functions.md).
- **Day 3 Status:** COMPLETED (Theory & Quiz); original `Day 1-7: Network+` video playlist is in progress.

### 2026-12-13 — Day 2 (Personal Session COMPLETED & Closed)
- Completed Day 2 theory and hands-on exercises covering IPv4 addressing, private/public/special IP ranges (APIPA & cloud metadata IP), CIDR & subnetting (`ipcalc` + manual `192.168.1.100/26` calculation), LAN host discovery (`nmap -sn <LOCAL_SUBNET>/24` finding 6 active devices), ARP inspection (`ip neigh show <GATEWAY_IP>` → `<ROUTER_MAC>` and Wireshark `arp` capture), TCP/UDP & common ports, and loopback vs. LAN exposure analysis for CUPS `631/tcp` (`nmap -sV`, `systemctl status cups`, `sudo ss -lntp`, `nmap -sT -p 631`).
- Created [`my-notes/day-02-ipv4-subnetting-network-discovery.md`](my-notes/day-02-ipv4-subnetting-network-discovery.md) with all 13 activities, commands, verified findings (with personal LAN subnet/IPs replaced by anonymized illustrative examples and router MAC redacted), security observations, and checklist.
- **Day 2 Status:** COMPLETED & CLOSED (Personal Practical Session); original `Day 1-7: Network+` video playlist remains pending.

### 2026-12-05 — Day 1 (Personal Session COMPLETED)
- Finished remaining Day 1 practical networking tasks on Kali Linux: inspected the ARP neighbor table (`ip neigh`), studied neighbor states (`REACHABLE`, `STALE`, `DELAY`, `PROBE`, `FAILED`), analyzed live ARP Request and ARP Reply frames in Wireshark, and completed the Day 1 networking & ARP knowledge assessment (**3/3** on ARP).
- Updated [`my-notes/day-01-networking-fundamentals.md`](my-notes/day-01-networking-fundamentals.md) with all 16 activities, sanitized Wireshark findings, 13 core networking concepts, and assessment results.
- Distinguished personal Day 1 practical completion from the original challenge's `Day 1-7: Network+` video playlist requirements (which remain pending).
- **Day 2 Status:** NOT STARTED.

### 2026-12-04 — Day 1 (Started)
- Completed the first 11 hands-on networking exercises on Kali Linux (`ip addr`, `ping`, `ip -s link`, `ip route`, `getent`, `/etc/resolv.conf`, `which traceroute`, `traceroute`).
- Documented commands, sanitized outputs, and SOC/pentesting/automation takeaways in [`my-notes/day-01-networking-fundamentals.md`](my-notes/day-01-networking-fundamentals.md).

*(Future daily updates will be appended here as each session progresses.)*

---

## Roadmap Tracker

### Days 1–7: Network+
- [x] **Day 1 (Personal Practical Session):** Networking Fundamentals — interfaces, loopback/ICMP, routing, DNS, traceroute, `ip neigh` & ARP states, Wireshark ARP analysis, assessment (`3/3`) *(COMPLETED — see [Day 1 Notes](my-notes/day-01-networking-fundamentals.md); original N10-009 playlist still pending)*
- [x] **Day 2 (Personal Practical Session):** Network+ — IPv4 addressing, subnetting, CIDR, private/public & special IPs, `ipcalc`, `nmap` LAN discovery, ARP (`ip neigh` & Wireshark), TCP/UDP & ports, localhost vs. LAN service exposure (`ss`, `systemctl`, `nmap`) *(COMPLETED & CLOSED — see [Day 2 Notes](my-notes/day-02-ipv4-subnetting-network-discovery.md); original N10-009 playlist still pending)*
- [x] **Day 3:** Network+ (N10-009) — OSI Model (7 layers), Networking Devices (Router, Switch, Firewall, Wireless AP), Networking Functions (VPN, DNS, DHCP, NAT, QoS, CDN), Security Automation Engineer mapping & 5-question quiz (`4/5` — `80%`) *(COMPLETED — see [Day 3 Notes](my-notes/day-03-osi-model-networking-devices-functions.md); remaining N10-009 playlist videos in progress)*
- [ ] **Day 4:** Network+ — DNS & DHCP (name resolution, dynamic addressing)
- [ ] **Day 5:** Network+ — Routing, switching, ARP, MAC addresses, default gateways
- [ ] **Day 6:** Network+ — Network topologies, firewalls, NAT, VLANs, VPNs
- [ ] **Day 7:** Network+ — Troubleshooting tools & week review (`ping`, `traceroute`, `dig`, `ss`, `ip`)

### Days 8–14: Security+
- [ ] **Day 8:** CIA Triad, security controls, AAA
- [ ] **Day 9:** Threats, vulnerabilities, attack vectors
- [ ] **Day 10:** Cryptography basics (hashing, symmetric/asymmetric, PKI)
- [ ] **Day 11:** Identity & Access Management (IAM)
- [ ] **Day 12:** Network security architecture & hardening
- [ ] **Day 13:** Incident response & security operations
- [ ] **Day 14:** Risk management, governance, & Security+ review

### Days 15–28: Linux
- [ ] Days 15–28: Linux fundamentals, permissions, processes, bash scripting, labs

### Days 29–42: Python
- [ ] Days 29–42: Python basics & security scripting

### Days 43–56: Traffic Analysis
- [ ] Days 43–56: Wireshark, `tcpdump`, Suricata

### Days 57–63: Git
- [ ] Days 57–63: Git fundamentals & branching

### Days 64–70: ELK
- [ ] Days 64–70: Elasticsearch, Logstash, Kibana

### Days 71–77: Cloud Platforms
- [ ] Days 71–77: GCP / AWS / Azure fundamentals

### Days 78–84: Review and Practice
- [ ] Days 78–84: TryHackMe, home lab, integrated mini-project

### Days 85–90: Hacking
- [ ] Days 85–90: Ethical hacking, Hack The Box, VulnHub

### Days 91–95: Bonus — Landing the Job
- [ ] Days 91–92: One-page resume (`cv.md`)
- [ ] Days 93–95: Job search & applications

---

## Personal Workspace Folders
- `my-notes/` — Study notes and command references
- `my-labs/` — Hands-on lab outputs and exercises
- `my-projects/` — Mini-projects and scripts
