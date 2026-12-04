# Shayan's 90 Days of Cybersecurity Progress

> **Rules:** Items are only marked `[x]` after completing the hands-on tasks and confirming them.

**Current Status:** Day 1: Networking Fundamentals — IN PROGRESS
**Started:** 2026-12-04
**Last Updated:** 2026-12-05
**Completed Exercises (Day 1):** 11
**Next Task:** `ip neigh` (inspect ARP and neighbor table)

---

## Day 1: Networking Fundamentals — IN PROGRESS

Detailed notes: [`my-notes/day-01-networking-fundamentals.md`](my-notes/day-01-networking-fundamentals.md)

### Completed Exercises (11)
- [x] 1. Inspect network interfaces using `ip addr` (`lo`, `wlan0`, `docker0`).
- [x] 2. Test loopback connectivity using `ping -c 4 127.0.0.1` (0% loss, avg `0.040 ms`, TTL `64`).
- [x] 3. Inspect interface statistics using `ip -s link` (RX/TX packets, bytes, errors, drops, MTU).
- [x] 4. Identify default gateway and local routing table using `ip route`.
- [x] 5. Test local router/default gateway connectivity using `ping` (0% loss, avg `2.565 ms`, TTL `64`).
- [x] 6. Test external IP connectivity using `ping -c 4 8.8.8.8` (0% loss, avg `40.107 ms`, TTL `115`).
- [x] 7. Perform DNS hostname lookup using `getent hosts google.com` (returned IPv6 `2a00:1450:4019:810::200e`).
- [x] 8. Perform IPv4 DNS lookup using `getent ahostsv4 google.com` (`142.250.202.142`, socket types `STREAM`/`DGRAM`/`RAW`).
- [x] 9. Inspect DNS resolver configuration via `cat /etc/resolv.conf` (NetworkManager-generated config).
- [x] 10. Verify `traceroute` installation using `which traceroute` (`/usr/sbin/traceroute`).
- [x] 11. Trace network path to `8.8.8.8` using `traceroute -4 -m 12 -w 2 8.8.8.8` (reached `dns.google` at hop 9).

### Pending — Do Not Mark Completed
- [ ] Inspect ARP and neighbor table using `ip neigh`.
- [ ] Learn ARP request and reply process and IP-to-MAC mapping.
- [ ] Complete any remaining Day 1 exercises from the original challenge.
- [ ] Take Day 1 knowledge assessment and revise networking concepts.

---

## Daily Updates Log

### 2026-12-04 — Day 1 (IN PROGRESS)
- Completed 11 hands-on networking exercises on Kali Linux (`ip addr`, `ping`, `ip -s link`, `ip route`, `getent`, `/etc/resolv.conf`, `which traceroute`, `traceroute`).
- Documented commands, sanitized outputs, and SOC/pentesting/automation takeaways in [`my-notes/day-01-networking-fundamentals.md`](my-notes/day-01-networking-fundamentals.md).
- **Next task:** Run `ip neigh` to inspect the ARP/neighbor cache.

*(Future daily updates will be appended here as each session progresses.)*

---

## Roadmap Tracker

### Days 1–7: Network+
- [ ] **Day 1:** Network+ Fundamentals — Host identity, interfaces, IPv4/loopback, OSI & TCP/IP models *(IN PROGRESS — see [Day 1 Notes](my-notes/day-01-networking-fundamentals.md))*
- [ ] **Day 2:** Network+ — IPv4 addressing, subnetting, CIDR, private vs. public IPs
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
