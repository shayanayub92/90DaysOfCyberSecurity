# Day 2 — IPv4 Addressing, Subnetting, Network Discovery & Local Service Exposure (Kali Linux)

- **Date:** 2026-12-12 – 2026-12-13
- **Environment:** Kali Linux (local `/24` LAN `<LOCAL_SUBNET>/24`, Kali LAN IP `<LOCAL_HOST_IP>`)
- **Tools Used:** Kali Linux, `ipcalc`, `nmap`, `ip`, `ss`, `systemctl`, Wireshark
- **Personal Day 2 Practical Learning Status:** **COMPLETED & CLOSED** (13/13 Activities)
- **Original Challenge Requirement (`Day 1-7: Network+`):** **PENDING** — Professor Messer's N10-009 Playlist videos and related original challenge practice questions/exercises remain pending.

> **Privacy Note:** In accordance with public GitHub privacy guidelines, my actual personal LAN subnet (`<LOCAL_SUBNET>/24`), default gateway IP (`<GATEWAY_IP>`), Kali LAN IP (`<LOCAL_HOST_IP>`), discovered LAN device IPs, router vendor details, and router MAC address (`<ROUTER_MAC>`) have been removed. Where `192.168.50.x` addresses (such as `192.168.50.0/24`, `192.168.50.1`, or `192.168.50.100`) appear in this document, they are **anonymized/illustrative examples only — not addresses I actually scanned**.

---

## Session Summary

Day 2 combined IPv4 addressing and subnetting theory with live network discovery, ARP traffic verification, and local service exposure analysis on Kali Linux. Across 13 structured activities, I studied IPv4 address anatomy, private vs. public IP ranges, special-purpose addresses (including APIPA and cloud metadata concepts), CIDR notation, and subnet calculations; verified subnet boundaries using `ipcalc` and manual math; discovered 6 active devices on my local `/24` LAN (`<LOCAL_SUBNET>/24`) with `nmap`; verified the router MAC address (`<ROUTER_MAC>`) via `ip neigh` and Wireshark ARP captures; reviewed TCP vs. UDP fundamentals and common service ports; and compared localhost (`127.0.0.1`) vs. my Kali LAN IP (`<LOCAL_HOST_IP>`) exposure for the CUPS service (`631/tcp`) using `nmap`, `systemctl`, and `ss`.

---

## All 13 Learning Activities

### Activity 1: IPv4 Addressing, Private vs. Public IPs & Special Ranges (Theory)
- **Topic:** IPv4 structure, public vs. private addressing, RFC 1918 ranges, and special-purpose IPv4 addresses.
- **Purpose:** Understand how 32-bit IPv4 addresses are structured and how to distinguish internal, special-purpose, and internet-routable addresses during network analysis.
- **Key Concepts Studied:**
  - **IPv4 Address Structure:** 32 bits divided into 4 octets (8 bits each, `0–255` per octet).
  - **Public vs. Private IPv4 Addresses:**
    - **Private (RFC 1918)** addresses are used on internal networks and are not directly routable on the public internet without NAT:
      - `10.0.0.0/8` (`10.0.0.0 – 10.255.255.255`)
      - `172.16.0.0/12` (`172.16.0.0 – 172.31.255.255`)
      - `192.168.0.0/16` (`192.168.0.0 – 192.168.255.255`)
    - **Public** addresses are globally routable across the internet.
  - **Special IPv4 Concepts:**
    - **APIPA (`169.254.0.0/16`):** Automatic Private IP Addressing assigned when DHCP fails.
    - **Cloud Metadata IP (`169.254.169.254`):** Link-local metadata endpoint used by cloud instances (e.g., AWS/GCP/Azure IMDS).
- **Security Observation:**
  - **SOC & Cloud Security:** Distinguishing RFC 1918 lateral movement from public egress helps triage alerts quickly, while unexpected requests to `169.254.169.254` from web applications are a strong indicator of Server-Side Request Forgery (SSRF) targeting cloud credentials.

---

### Activity 2: CIDR Notation & Subnetting Fundamentals (Theory)
- **Topic:** CIDR notation, subnet masks, network address, broadcast address, first/last usable host, and usable host counts.
- **Purpose:** Learn how subnet masks divide an IPv4 address into network and host bits and how to determine valid host ranges.
- **Key Concepts Studied:**
  - **CIDR Notation (`/n`):** Indicates how many leading bits belong to the network portion (`1`s in the subnet mask), leaving $h = 32 - n$ host bits.
  - **Subnet Mask:** Bitmask separating the network ID from the host ID.
  - **Key Subnet Boundaries:**
    - **Network Address:** First address in the subnet (all host bits `0`); identifies the subnet itself.
    - **Broadcast Address:** Last address in the subnet (all host bits `1`); reaches all hosts on the subnet.
    - **First & Last Usable Host:** The addresses immediately after the network address and immediately before the broadcast address.
    - **Usable Hosts Formula:** $2^h - 2$ (subtracting the network and broadcast addresses).
- **Security Observation:**
  - **Pentesting & Network Segmentation:** Accurate CIDR calculation prevents scanning out-of-scope targets and clarifies which hosts can communicate directly at Layer 2 versus traversing a router/firewall.

---

### Activity 3: Practical Subnetting with `ipcalc` — `192.168.10.75/26`
- **Command / Task:**
  ```bash
  ipcalc 192.168.10.75/26
  ```
- **Purpose:** Calculate and verify the subnet boundaries and usable host capacity for a `/26` Class C private subnet.
- **Observed Results:**
  - **Network:** `192.168.10.64/26`
  - **Host range:** `192.168.10.65 - 192.168.10.126`
  - **Broadcast:** `192.168.10.127`
  - **Usable hosts:** `62`
- **What I Learned:**
  - A `/26` mask (`255.255.255.192`) leaves 6 host bits ($2^6 - 2 = 62$ usable hosts) and splits a `/24` into blocks of 64 addresses (`0–63`, `64–127`, `128–191`, `192–255`), placing `.75` in the `.64/26` block.
- **Security Observation:**
  - Helps confirm exact scan boundaries when an assessment scope specifies a subdivided `/26` segment rather than a full `/24`.

---

### Activity 4: Practical Subnetting with `ipcalc` — `10.10.20.130/25`
- **Command / Task:**
  ```bash
  ipcalc 10.10.20.130/25
  ```
- **Purpose:** Inspect how a `/25` prefix splits a `10.10.20.0/24` block in half.
- **Observed Results:**
  - **Network:** `10.10.20.128/25`
  - **Host range:** `10.10.20.129 - 10.10.20.254`
  - **Broadcast:** `10.10.20.255`
  - **Usable hosts:** `126`
- **What I Learned:**
  - A `/25` mask (`255.255.255.128`) leaves 7 host bits ($2^7 - 2 = 126$ usable hosts) with a block size of 128, placing `.130` in the second half (`128–255`).
- **Security Observation:**
  - Even when two hosts share the first three octets (`10.10.20.x`), `.50/25` and `.130/25` sit in separate subnets and cannot reach each other without routing.

---

### Activity 5: Practical Subnetting with `ipcalc` — `172.17.0.1/16`
- **Command / Task:**
  ```bash
  ipcalc 172.17.0.1/16
  ```
- **Purpose:** Calculate the full subnet span for the `/16` private subnet used by Docker's default `docker0` bridge (`172.17.0.1/16`, seen on Day 1).
- **Observed Results:**
  - **Network:** `172.17.0.0/16`
  - **Host range:** `172.17.0.1 - 172.17.255.254`
  - **Broadcast:** `172.17.255.255`
  - **Usable hosts:** `65,534`
- **What I Learned:**
  - A `/16` mask (`255.255.0.0`) leaves 16 host bits ($2^{16} - 2 = 65,534$ usable hosts), spanning the entire third and fourth octets from `172.17.0.0` to `172.17.255.255`.
- **Security Observation:**
  - Oversized `/16` internal networks widen the local broadcast domain and lateral-movement discovery surface if not segmented into smaller subnets or VLANs.

---

### Activity 6: Manual Subnetting Exercise — `192.168.1.100/26`
- **Task:** Calculate subnet boundaries manually without a calculator for `192.168.1.100/26`.
- **Purpose:** Build confidence solving CIDR ranges by hand before verifying with tools.
- **Calculated Results:**
  - **IP:** `192.168.1.100/26`
  - **Network:** `192.168.1.64`
  - **Broadcast:** `192.168.1.127`
  - **Usable hosts:** `62` (`192.168.1.65 – 192.168.1.126`)
- **What I Learned:**
  - `/26` uses block size `64`; `100` falls between `64` and `127`, making `192.168.1.64` the network address and `192.168.1.127` the broadcast address.
- **Security Observation:**
  - Fast mental subnetting allows a SOC analyst to read CIDR firewall rules and routing tables immediately during live incident response.

---

### Activity 7: Network Discovery with Nmap (`nmap -sn <LOCAL_SUBNET>/24`)
- **Command / Task:**
  ```bash
  nmap -sn <LOCAL_SUBNET>/24   # Illustrative anonymized example: nmap -sn 192.168.50.0/24
  ```
  *(Executed against my actual local `/24` LAN subnet; `192.168.50.0/24` and the `192.168.50.x` addresses below are anonymized/illustrative example replacements, not addresses actually scanned.)*
- **Purpose:** Run a host discovery ("ping scan", `-sn`, no port scan) across the local `/24` Wi-Fi subnet to identify active devices.
- **Observed Results (actual count preserved; IPs anonymized with illustrative examples):**
  - Discovered **6 active devices** on my local `/24` LAN (`<LOCAL_SUBNET>/24`), represented below with anonymized/illustrative example IPs:
    - `<GATEWAY_IP>` *(illustrative example: `192.168.50.1`)* — Local router / default gateway
    - `<LAN_HOST_1>` *(illustrative example: `192.168.50.10`)* — Active LAN host
    - `<LAN_HOST_2>` *(illustrative example: `192.168.50.25`)* — Active LAN host
    - `<LAN_HOST_3>` *(illustrative example: `192.168.50.40`)* — Active LAN host
    - `<LAN_HOST_4>` *(illustrative example: `192.168.50.75`)* — Active LAN host
    - `<LOCAL_HOST_IP>` *(illustrative example: `192.168.50.100`)* — My Kali Linux machine
- **What I Learned:**
  - `nmap -sn` performs host discovery without scanning TCP/UDP ports, quickly mapping live IP hosts inside a target CIDR range.
- **Security Observation:**
  - **Recon & Asset Inventory:** Defenders run periodic host discovery to spot unauthorized ("rogue") devices on a LAN, while pentesters use it as an initial live-host enumeration step.

---

### Activity 8: ARP Cache & Wireshark Traffic Investigation (`ip neigh` & Wireshark)
- **Commands / Task:**
  ```bash
  ip neigh
  ip neigh show <GATEWAY_IP>   # Illustrative anonymized example: ip neigh show 192.168.50.1
  ```
  Plus live capture in **Wireshark** using the `arp` display filter while generating ARP traffic.
- **Purpose:** Inspect the kernel ARP cache for my default gateway (`<GATEWAY_IP>`) and verify live ARP Request and Reply packets on the wire.
- **Observed Results (sanitized):**
  - Confirmed router MAC address for my default gateway (`<GATEWAY_IP>`, illustrative example `192.168.50.1`): **`<ROUTER_MAC>`**
  - Observed live **ARP requests** and **ARP replies** in Wireshark using the `arp` display filter.
- **What I Learned:**
  - `ip neigh show <IP>` filters the neighbor table to a single target IP, and generating LAN traffic produces visible ARP Request/Reply exchanges in Wireshark.
- **Security Observation:**
  - Establishing a baseline of the real gateway IP-to-MAC mapping (`<GATEWAY_IP>` → `<ROUTER_MAC>`) helps detect ARP spoofing or rogue gateway impersonation.

---

### Activity 9: TCP vs. UDP Fundamentals & Common Service Ports (Theory)
- **Topic:** Transport-layer protocols (TCP and UDP) and well-known service ports.
- **Purpose:** Understand how Transport Layer protocols handle delivery and map common ports to their underlying network services.
- **Key Concepts Studied:**
  - **TCP (Transmission Control Protocol):** Connection-oriented (handshake), reliable delivery, ordered packets, acknowledgments, and retransmissions.
  - **UDP (User Datagram Protocol):** Connectionless, lower overhead, faster transmission without built-in delivery guarantees.
  - **Common Service Ports Reviewed:**
    - `21` — **FTP** (File Transfer Protocol)
    - `22` — **SSH** (Secure Shell)
    - `53` — **DNS** (Domain Name System)
    - `80` — **HTTP** (Hypertext Transfer Protocol)
    - `443` — **HTTPS** (HTTP Secure)
    - `631` — **IPP** (Internet Printing Protocol)
- **Security Observation:**
  - Identifying open ports and whether services run over TCP or UDP is essential for attack surface mapping, firewall auditing, and recognizing insecure plaintext services (such as FTP/HTTP).

---

### Activity 10: Local Service & Version Investigation with Nmap (`sudo nmap -sV 127.0.0.1`)
- **Command / Task:**
  ```bash
  sudo nmap -sV 127.0.0.1
  ```
- **Purpose:** Scan the local loopback address (`127.0.0.1`) with service/version detection (`-sV`) to identify listening services and software versions.
- **Observed Results:**
  - **Port:** `631/tcp` **open**
  - **Service:** `IPP` (Internet Printing Protocol)
  - **Version:** `CUPS 2.4`
- **What I Learned:**
  - `-sV` probes open ports to fingerprint the running application and version (`CUPS 2.4`), going beyond simple port state checks.
- **Security Observation:**
  - Service version enumeration (`-sV`) is how defenders check for outdated software and how attackers look for version-specific CVEs.

---

### Activity 11: CUPS Service & Process Investigation (`systemctl status cups`)
- **Command / Task:**
  ```bash
  systemctl status cups
  ```
- **Purpose:** Verify the systemd service state and running processes behind port `631/tcp` discovered by Nmap.
- **Observed Results:**
  - Confirmed **CUPS Scheduler** was **active and running**.
  - Identified printing-related processes including **`cupsd`**, **`foo2zjs`**, and **Ghostscript**.
- **What I Learned:**
  - Correlating an open port (`631/tcp`) with `systemctl status` connects network scan findings directly to the OS daemon and child processes responsible for them.
- **Security Observation:**
  - Always verify unexpected open ports at the OS service/process level to confirm whether the listener is legitimate or unauthorized.

---

### Activity 12: Listening Port Investigation (`sudo ss -lntp`)
- **Command / Task:**
  ```bash
  sudo ss -lntp
  ```
- **Purpose:** List all listening TCP sockets (`-l` listening, `-n` numeric ports, `-t` TCP, `-p` process info) and see which IP addresses they are bound to.
- **Observed Results:**
  - Observed listening services:
    - Antigravity internal services
    - Language server processes
    - **CUPS** bound to **`127.0.0.1:631`** (IPv4 loopback)
    - **CUPS** bound to **`[::1]:631`** (IPv6 loopback)
  - **All listed listeners were bound exclusively to loopback addresses.**
- **What I Learned:**
  - Reading the **Local Address:Port** column in `ss -lntp` reveals whether a service is bound only to loopback (`127.0.0.1` / `[::1]`) or exposed on `0.0.0.0` / a LAN interface.
- **Security Observation:**
  - Binding internal or administrative services to loopback prevents remote hosts on the network from reaching them directly, shrinking the host's remote attack surface.

---

### Activity 13: Localhost vs. LAN Port Exposure Comparison (`nmap -sT -p 631`)
- **Commands / Task:**
  ```bash
  sudo nmap -sT -p 631 127.0.0.1
  sudo nmap -sT -p 631 <LOCAL_HOST_IP>   # Illustrative anonymized example: sudo nmap -sT -p 631 192.168.50.100
  ```
  *(Executed against `127.0.0.1` and my Kali machine's actual Wi-Fi LAN IP `<LOCAL_HOST_IP>`; `192.168.50.100` is an anonymized/illustrative example only, not an IP I scanned.)*
- **Purpose:** Test TCP connect scan (`-sT`) reachability on port `631` against the loopback IP (`127.0.0.1`) versus my Kali Wi-Fi LAN IP (`<LOCAL_HOST_IP>`).
- **Observed Results:**
  - `sudo nmap -sT -p 631 127.0.0.1` → **Port `631/tcp`: `OPEN`**
  - `sudo nmap -sT -p 631 <LOCAL_HOST_IP>` *(illustrative example: `192.168.50.100`)* → **Port `631/tcp`: `CLOSED`**
- **What I Learned:**
  - A service bound only to `127.0.0.1` / `[::1]` accepts connections locally on loopback (`OPEN`) while refusing connections on the host's LAN interface (`CLOSED`).
- **Security Observation:**
  - **Host Hardening Principle:** Demonstrated firsthand the difference between a **locally accessible service** and a **network-exposed service**. Scanning only `127.0.0.1` shows what local users/processes can reach, whereas scanning the Kali LAN IP (`<LOCAL_HOST_IP>`) reflects what other devices on the network can actually target.

---

## Practical Subnetting & Port Findings Summary

| Target / Input | Network | Usable Host Range | Broadcast | Usable Hosts |
| :--- | :--- | :--- | :--- | :---: |
| `192.168.10.75/26` (`ipcalc`) | `192.168.10.64/26` | `192.168.10.65 - 192.168.10.126` | `192.168.10.127` | 62 |
| `10.10.20.130/25` (`ipcalc`) | `10.10.20.128/25` | `10.10.20.129 - 10.10.20.254` | `10.10.20.255` | 126 |
| `172.17.0.1/16` (`ipcalc`) | `172.17.0.0/16` | `172.17.0.1 - 172.17.255.254` | `172.17.255.255` | 65,534 |
| `192.168.1.100/26` (Manual) | `192.168.1.64` | `192.168.1.65 - 192.168.1.126` | `192.168.1.127` | 62 |

### Loopback vs. LAN Service Exposure (`631/tcp` — CUPS 2.4 / IPP)

| Target IP Tested | Interface Scope | `nmap -sT -p 631` Result | Binding Verified via `ss -lntp` |
| :--- | :--- | :---: | :--- |
| `127.0.0.1` | Loopback (`lo`) | **OPEN** | `127.0.0.1:631` / `[::1]:631` |
| `<LOCAL_HOST_IP>` *(illustrative anonymized example: `192.168.50.100`)* | Wi-Fi LAN IP | **CLOSED** | Not bound to LAN IP |

---

## Day 2 Checklists

### Personal Day 2 Practical Learning Session — COMPLETED & CLOSED (13/13)
- [x] 1. Study IPv4 addressing structure, public vs. private IPs, RFC 1918 ranges, APIPA, and cloud metadata IP concepts
- [x] 2. Study CIDR notation, subnet masks, network/broadcast addresses, usable host ranges, and host counts
- [x] 3. Calculate and verify `192.168.10.75/26` with `ipcalc` (62 usable hosts)
- [x] 4. Calculate and verify `10.10.20.130/25` with `ipcalc` (126 usable hosts)
- [x] 5. Calculate and verify `172.17.0.1/16` with `ipcalc` (65,534 usable hosts)
- [x] 6. Complete manual subnetting exercise for `192.168.1.100/26` (`192.168.1.64` network, `192.168.1.127` broadcast, 62 usable hosts)
- [x] 7. Perform LAN host discovery with `nmap -sn <LOCAL_SUBNET>/24` *(illustrative anonymized example: `192.168.50.0/24`)* — 6 active devices discovered on local `/24` LAN
- [x] 8. Investigate router ARP entry (`ip neigh`, `ip neigh show <GATEWAY_IP>` → `<ROUTER_MAC>`) and capture ARP requests/replies in Wireshark
- [x] 9. Study TCP vs. UDP fundamentals and common service ports (`21`, `22`, `53`, `80`, `443`, `631`)
- [x] 10. Perform local service/version scan with `sudo nmap -sV 127.0.0.1` (identified `631/tcp` IPP / `CUPS 2.4`)
- [x] 11. Inspect CUPS service status and processes with `systemctl status cups` (`cupsd`, `foo2zjs`, Ghostscript)
- [x] 12. Inspect listening TCP sockets with `sudo ss -lntp` (all listeners bound to loopback)
- [x] 13. Compare localhost vs. LAN exposure (`sudo nmap -sT -p 631 127.0.0.1` OPEN vs. `sudo nmap -sT -p 631 <LOCAL_HOST_IP>` CLOSED)

### Original Challenge Requirements (`Day 1-7: Network+` in `README.md` / `learn.md`) — PENDING
- [ ] Watch videos from Professor Messer's N10-009 Playlist (`README.md` / `learn.md`)
- [ ] Complete any remaining related Network+ practice questions or exercises from the original challenge playlist
