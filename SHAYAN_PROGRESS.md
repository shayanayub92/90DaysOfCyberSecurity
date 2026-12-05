# Shayan's 90 Days of Cybersecurity Progress

> **Rules:** Items are only marked `[x]` after completing the hands-on tasks and confirming them. Personal practical sessions are tracked separately from the upstream challenge's multi-day video playlists so nothing is marked complete prematurely.

**Personal Day 1 Status:** Day 1: Networking Fundamentals — **COMPLETED** (16/16 Activities)
**Original Challenge (`Day 1-7: Network+`) Status:** **PENDING** (Professor Messer N10-009 Playlist & related playlist exercises remain)
**Day 2 Status:** **NOT STARTED**
**Started:** 2026-12-04
**Last Updated:** 2026-12-05
**Completed Activities (Day 1):** 16
**Tools Used (Day 1):** Kali Linux, terminal, `ping`, `traceroute`, Wireshark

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

## Daily Updates Log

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
- [ ] **Day 2:** Network+ — IPv4 addressing, subnetting, CIDR, private vs. public IPs *(NOT STARTED)*
- [ ] **Day 3:** Network+ — Ports, protocols (TCP vs. UDP), sockets, listening services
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
