# Day 1 — Networking Fundamentals (Kali Linux)

- **Date:** 2026-12-04 – 2026-12-05
- **Environment:** Kali Linux (`wlan0`)
- **Tools Used:** Kali Linux, terminal (`ip`, `ping`, `getent`), `traceroute`, Wireshark
- **Personal Day 1 Practical Learning Status:** **COMPLETED** (16/16 Activities)
- **Original Challenge Requirement (`Day 1-7: Network+`):** **PENDING** — Professor Messer's N10-009 Playlist videos and related original challenge practice questions/exercises have not yet been marked complete.

> **Privacy Note:** In accordance with public GitHub privacy guidelines, local host IP addresses (`<LOCAL_HOST_IP>`), default gateway IP addresses (`<GATEWAY_IP>`), local subnet prefixes (`<LOCAL_SUBNET>/24`), hardware MAC addresses (`<REDACTED_MAC>`, `<ROUTER_MAC>`), and ISP-identifying traceroute hops have been redacted in this document.

---

## Session Summary

Day 1 built a hands-on, terminal-first foundation in host and local-area networking on Kali Linux. Across 16 structured activities, I progressed from inspecting local interfaces and Layer 2/Layer 3 statistics, verifying loopback and local router reachability, testing external IP connectivity, analyzing DNS resolution and resolver settings, tracing multi-hop paths to `8.8.8.8`, inspecting the ARP neighbor cache (`ip neigh`) and neighbor lifecycle states, analyzing live ARP Request and ARP Reply frames in Wireshark, and completing a Day 1 networking and ARP knowledge assessment (`3/3` on ARP).

---

## All 16 Learning Activities

### Activity 1: Inspect Network Interfaces (`ip addr`)
- **Command / Task:**
  ```bash
  ip addr
  ```
- **Purpose:** List all network interfaces on the Linux host along with their link states, Layer 2 MAC addresses, and Layer 3 IPv4/IPv6 addresses.
- **What I Observed:**
  1. **`lo` (Loopback):** IPv4 `127.0.0.1` — virtual interface for internal host-only communication.
  2. **`wlan0` (Wi-Fi):** IPv4 `<LOCAL_HOST_IP>/24` (private RFC 1918 LAN IP), MAC `<REDACTED_MAC>`, plus an IPv6 link-local (`fe80::...`) address.
  3. **`docker0` (Docker Bridge):** IPv4 `172.17.0.1/16`, link state `DOWN`.
- **What I Learned:**
  - Logical Layer 3 IP addresses are used for routing, whereas hardware Layer 2 MAC addresses are used for local segment delivery.
  - Difference between physical interfaces (`wlan0`) and virtual interfaces (`lo`, `docker0`).
- **Cybersecurity Relevance:**
  - **SOC Analysis:** Helps verify which interface/IP generated log activity and spot unexpected tunnel or bridge interfaces (e.g., `tun0`).
  - **Penetration Testing & Automation:** Confirms the active attack interface and local IP before running scans, listeners, or scripts.

---

### Activity 2: Test Loopback Connectivity (`ping -c 4 127.0.0.1`)
- **Command / Task:**
  ```bash
  ping -c 4 127.0.0.1
  ```
- **Purpose:** Verify that the local TCP/IP networking stack works internally by sending 4 (`-c 4`) ICMP Echo Requests to the loopback address.
- **What I Observed:**
  - 4 packets transmitted, 4 packets received, **0% packet loss**.
  - Average latency: **`0.040 ms`**, TTL: **`64`**.
- **What I Learned:**
  - `ping` uses ICMP Echo Request and Echo Reply packets; `-c 4` limits the count on Linux.
  - Traffic to `127.0.0.1` never leaves the host.
  - ICMP sequence numbers detect packet loss/reordering, and TTL prevents infinite routing loops.
- **Cybersecurity Relevance:**
  - **Incident Triage:** Separates local OS stack failures from physical link, switch, or firewall issues.
  - **Pentesting:** Default OS TTL values (e.g., `64` on Linux) aid passive OS fingerprinting.

---

### Activity 3: Inspect Interface Statistics (`ip -s link`)
- **Command / Task:**
  ```bash
  ip -s link
  ```
- **Purpose:** Inspect Layer 2 interface traffic counters (`-s`), including received (RX) and transmitted (TX) packets, bytes, errors, drops, and MTU.
- **What I Observed:**
  - **`lo`:** RX `16,352` packets | TX `16,352` packets | RX/TX errors: `0` | RX/TX dropped: `0`.
  - **`wlan0`:** RX `133,303` packets (`152,276,156` bytes / ~152.3 MB) | TX `76,832` packets (`35,084,915` bytes / ~35.1 MB) | RX/TX errors: `0` | RX/TX dropped: `0`.
  - **`docker0`:** RX `0` packets | TX `0` packets | State: `DOWN`, `NO-CARRIER` | TX dropped: `2`.
- **What I Learned:**
  - Meaning of RX/TX counters, error/drop indicators, and MTU (Maximum Transmission Unit).
  - Virtual interfaces remain visible in link statistics even when `DOWN`.
- **Cybersecurity Relevance:**
  - **SOC Analysis:** Abnormal spikes in `TX` bytes can flag data exfiltration or beaconing, while rising drops/errors may indicate congestion or DoS activity.

---

### Activity 4: Inspect Routing Table and Default Gateway (`ip route`)
- **Command / Task:**
  ```bash
  ip route
  ```
- **Purpose:** View the kernel routing table to see which traffic stays on local subnets and which gateway forwards external traffic.
- **What I Observed (sanitized):**
  ```text
  default via <GATEWAY_IP> dev wlan0 proto dhcp src <LOCAL_HOST_IP> metric 600
  172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
  <LOCAL_SUBNET>/24 dev wlan0 proto kernel scope link src <LOCAL_HOST_IP> metric 600
  ```
- **What I Learned:**
  - Identified the default gateway (`<GATEWAY_IP>`), source IP (`<LOCAL_HOST_IP>`), active interface (`wlan0`), and local `/24` subnet.
  - `proto dhcp` shows the IP and default route were assigned dynamically via DHCP.
- **Cybersecurity Relevance:**
  - **SOC & Pentesting:** Detects rogue gateways, malicious route injections, or VPN hijacks, and defines the local subnet scope during discovery.

---

### Activity 5: Test Router / Default Gateway Connectivity (`ping -c 4 <GATEWAY_IP>`)
- **Command / Task:**
  ```bash
  ping -c 4 <GATEWAY_IP>
  ```
  *(Executed against the local router/default gateway IP on the LAN.)*
- **Purpose:** Verify Layer 3 reachability between the Kali host and the local router over Wi-Fi (`wlan0`).
- **What I Observed:**
  - 4 packets transmitted, 4 packets received, **0% packet loss**.
  - Latency: min **`1.409 ms`**, avg **`2.565 ms`**, max **`3.138 ms`**, TTL: **`64`**.
- **What I Learned:**
  - The host communicates cleanly with the default gateway; wireless LAN RTT (`~2.5 ms`) is noticeably higher than internal loopback (`0.040 ms`).
- **Cybersecurity Relevance:**
  - **Troubleshooting & Recon:** Confirms LAN reachability before blaming upstream ISP paths or external firewalls (keeping in mind some hardened routers drop ICMP).

---

### Activity 6: Test External IP Connectivity (`ping -c 4 8.8.8.8`)
- **Command / Task:**
  ```bash
  ping -c 4 8.8.8.8
  ```
- **Purpose:** Test outbound internet routing to a public IP (`8.8.8.8`, Google Public DNS) without relying on DNS resolution.
- **What I Observed:**
  - 4 packets transmitted, 4 packets received, **0% packet loss**.
  - Latency: min **`38.658 ms`**, avg **`40.107 ms`**, max **`40.692 ms`**, TTL: **`115`**.
- **What I Learned:**
  - External internet routing works; traversing multiple internet hops raises latency (`~40 ms`) compared to the local gateway (`~2.5 ms`).
- **Cybersecurity Relevance:**
  - **SOC Triage & Pentesting:** Isolates routing/egress failures from DNS failures—if `8.8.8.8` succeeds while domain names fail, DNS is the broken layer.

---

### Activity 7: Test DNS Resolution (`getent hosts google.com`)
- **Command / Task:**
  ```bash
  getent hosts google.com
  ```
- **Purpose:** Resolve a domain name through the system's Name Service Switch (`NSS`) and DNS resolver just like standard Linux applications.
- **What I Observed:**
  ```text
  2a00:1450:4019:810::200e google.com
  ```
- **What I Learned:**
  - DNS resolution succeeded and returned an **IPv6** address for `google.com`.
- **Cybersecurity Relevance:**
  - **SOC Analysis:** DNS resolution logs help uncover Command & Control (C2) domains, DGA activity, and DNS tunneling; knowing IPv6 vs. IPv4 preference avoids recon blind spots.

---

### Activity 8: Test IPv4 DNS Resolution (`getent ahostsv4 google.com`)
- **Command / Task:**
  ```bash
  getent ahostsv4 google.com
  ```
- **Purpose:** Force an IPv4-only lookup (`ahostsv4`) for `google.com` and inspect the returned address and socket types.
- **What I Observed:**
  ```text
  142.250.202.142 STREAM google.com
  142.250.202.142 DGRAM
  142.250.202.142 RAW
  ```
- **What I Learned:**
  - IPv4 resolution returned `142.250.202.142`.
  - `STREAM` (TCP-style), `DGRAM` (UDP-style), and `RAW` indicate socket types, not separate IP addresses.
- **Cybersecurity Relevance:**
  - **Automation & Pentesting:** Useful when tooling or target services require explicit IPv4 resolution.

---

### Activity 9: Inspect DNS Resolver Configuration (`cat /etc/resolv.conf`)
- **Command / Task:**
  ```bash
  cat /etc/resolv.conf
  ```
- **Purpose:** Identify which DNS nameserver(s) the Linux host queries when resolving hostnames.
- **What I Observed (sanitized):**
  ```text
  # Generated by NetworkManager
  nameserver <GATEWAY_IP>
  ```
- **What I Learned:**
  - `NetworkManager` auto-generates `/etc/resolv.conf`, pointing queries to the local router (`<GATEWAY_IP>`), which forwards them upstream.
- **Cybersecurity Relevance:**
  - **SOC & Pentesting:** Detects DNS hijacking (unauthorized `nameserver` entries) and, on enterprise networks, often reveals internal Domain Controller / DNS servers.

---

### Activity 10: Check Traceroute Installation (`which traceroute`)
- **Command / Task:**
  ```bash
  which traceroute
  ```
- **Purpose:** Verify whether the `traceroute` utility is installed and locate its binary in `$PATH`.
- **What I Observed:**
  ```text
  /usr/sbin/traceroute
  ```
- **What I Learned:**
  - `traceroute` is pre-installed on Kali Linux at `/usr/sbin/traceroute`.
- **Cybersecurity Relevance:**
  - **Security Automation:** Checking binary paths (`which` / `command -v`) prevents script failures across different hosts.

---

### Activity 11: Network Path Analysis (`traceroute -4 -m 12 -w 2 8.8.8.8`)
- **Command / Task:**
  ```bash
  traceroute -4 -m 12 -w 2 8.8.8.8
  ```
- **Purpose:** Discover each Layer 3 hop along the IPv4 path to `8.8.8.8` (`-4` IPv4, `-m 12` max 12 hops, `-w 2` 2-second timeout).
- **What I Observed (local & ISP hops sanitized):**
  ```text
  traceroute to 8.8.8.8 (8.8.8.8), 12 hops max, 60 byte packets
   1  _gateway (<GATEWAY_IP>)  4.752 ms  4.710 ms  4.771 ms
   2  <ISP_PRIVATE_HOP_1> (10.x.x.x)  8.433 ms  8.425 ms  8.700 ms
   3  <ISP_PRIVATE_HOP_2> (10.x.x.x)  10.536 ms  10.529 ms  10.764 ms
   4  <ISP_PUBLIC_HOP_1>  8.631 ms  8.624 ms  8.617 ms
   5  <ISP_PUBLIC_HOP_2>  27.817 ms  27.853 ms  28.024 ms
   6  <ISP_PUBLIC_HOP_3>  28.056 ms  24.569 ms  24.635 ms
   7  72.14.194.14 (72.14.194.14)  41.668 ms 142.250.165.127 (142.250.165.127)  39.385 ms 72.14.204.14 (72.14.204.14)  41.450 ms
   8  * 209.85.245.29 (209.85.245.29)  48.040 ms 192.178.105.241 (192.178.105.241)  42.725 ms
   9  142.250.211.123 (142.250.211.123)  42.591 ms 172.253.79.255 (172.253.79.255)  48.251 ms dns.google (8.8.8.8)  42.723 ms
  ```
- **What I Learned:**
  - Reached `dns.google (8.8.8.8)` at **hop 9**.
  - Hop 1 is the local router; hops 2–3 use `10.0.0.0/8` private ISP/carrier addressing; hops 4–9 traverse ISP and Google backbone routers.
  - Multiple IPs on one hop show load-balanced paths; a `*` (seen on one probe at hop 8) indicates a timed-out probe, often from ICMP rate-limiting.
- **Cybersecurity Relevance:**
  - **SOC & Recon:** Pinpoints latency bottlenecks, NAT boundaries, and filtering devices between a host and its destination.

---

### Activity 12: Inspect ARP Neighbor Table (`ip neigh`)
- **Command / Task:**
  ```bash
  ip neigh
  ```
- **Purpose:** View the Linux kernel's ARP/neighbor table to confirm how local IPv4 addresses are mapped to Layer 2 link-layer (`lladdr`) MAC addresses.
- **What I Observed (sanitized):**
  - Observed the local default gateway (`<GATEWAY_IP>`) mapped in the neighbor table to the router's MAC address (`<ROUTER_MAC>`, reported under `lladdr`).
- **What I Learned:**
  - `ip neigh` shows the cached IP-to-MAC mappings used for Layer 2 frame delivery on the local network.
  - `lladdr` stands for **link-layer address** (the device's MAC address).
- **Cybersecurity Relevance:**
  - **SOC & Defense:** Checking `ip neigh` detects **ARP spoofing/poisoning**—for example, if the gateway IP suddenly maps to a different MAC address or two distinct IPs resolve to the same MAC address.

---

### Activity 13: ARP Neighbor States (`REACHABLE`, `STALE`, `DELAY`, `PROBE`, `FAILED`)
- **Command / Task:** Study and interpret the five Linux neighbor cache states shown by `ip neigh`.
- **Purpose:** Understand how the kernel tracks and revalidates Layer 2 reachability over time.
- **What I Observed:**
  - Reviewed the neighbor state machine alongside the active gateway entry in `ip neigh`:
    - `REACHABLE`: Neighbor was recently confirmed reachable.
    - `STALE`: Cached entry has aged past its freshness window and will need verification on future use.
    - `DELAY`: Traffic was sent to a `STALE` entry; kernel is briefly waiting for upper-layer reachability confirmation before actively probing.
    - `PROBE`: Kernel is actively sending unicast ARP/neighbor probes to verify the neighbor is still alive.
    - `FAILED`: Neighbor resolution failed (no ARP/neighbor reply received).
- **What I Learned:**
  - Neighbor entries are dynamic rather than static; the kernel refreshes `STALE` entries through `DELAY` and `PROBE` before marking an unreachable host `FAILED`.
- **Cybersecurity Relevance:**
  - **SOC Analysis:** Bursts of `FAILED` entries can indicate internal subnet scanning against unused IPs or host isolation, while unexpected state resets paired with a changed `lladdr` point toward active ARP spoofing.

---

### Activity 14: Wireshark ARP Request Analysis
- **Command / Task:** Capture and inspect an **ARP Request** frame in Wireshark on the local Wi-Fi network.
- **Purpose:** Observe how a host asks the local network for the MAC address belonging to an IPv4 address (specifically the default gateway).
- **What I Observed (sanitized):**
  - **Opcode:** `Request`
  - **Sender IP:** `<LOCAL_HOST_IP>`
  - **Target IP:** `<GATEWAY_IP>`
  - **Distribution:** Sent as a **broadcast** frame to all hosts on the local broadcast domain.
- **What I Learned:**
  - An **ARP Request is broadcast** so every device on the local Layer 2 segment receives the question ("Who has `<GATEWAY_IP>`? Tell `<LOCAL_HOST_IP>`").
  - ARP resolves local IPv4 addresses to MAC addresses before Layer 2 frames can be sent.
- **Cybersecurity Relevance:**
  - **Threat Detection:** High volumes of ARP Requests across sequential IPs in Wireshark or IDS logs indicate LAN host enumeration / ARP scanning (`arp-scan`, `nmap -PR`).

---

### Activity 15: Wireshark ARP Reply Analysis
- **Command / Task:** Capture and inspect the corresponding **ARP Reply** frame in Wireshark.
- **Purpose:** Verify how the target device answers an ARP Request and provides its hardware MAC address.
- **What I Observed (sanitized):**
  - **Opcode:** `Reply`
  - **Sender IP:** `<GATEWAY_IP>`
  - **Sender MAC:** `<ROUTER_MAC>` *(matched the router MAC observed in `ip neigh`)*
  - **Target IP:** `<LOCAL_HOST_IP>`
- **What I Learned:**
  - An **ARP Reply is usually unicast** directly back to the requesting host.
  - Matching the ARP Reply's Sender MAC to `ip neigh`'s `lladdr` confirms how the OS populates its ARP cache.
- **Cybersecurity Relevance:**
  - **ARP Spoofing & MITM:** Because ARP has no built-in authentication, an attacker on the same LAN can send forged ARP Replies claiming their MAC owns `<GATEWAY_IP>`. Victims then forward traffic to the attacker instead of the real router, enabling **traffic interception and Man-in-the-Middle (MITM) attacks**.

---

### Activity 16: Day 1 Networking and ARP Knowledge Assessment
- **Command / Task:** Complete the Day 1 knowledge check covering ARP mechanics, `ip neigh`, ARP spoofing, and DNS resolution.
- **Purpose:** Confirm understanding of Day 1 practical networking concepts before concluding the session.
- **What I Observed:**
  - **ARP gateway MAC question:** Correct after revision
  - **ARP broadcast question:** Correct
  - **`lladdr` meaning:** Correct
  - **ARP spoofing purpose:** Correct
  - **DNS domain-to-IP question:** Correct
  - **ARP assessment score:** **`3/3`**
- **What I Learned:**
  - Solidified how ARP Requests (broadcast) and ARP Replies (unicast) populate `lladdr` in `ip neigh`, why ARP spoofing enables MITM interception, and how DNS differs from ARP.
- **Cybersecurity Relevance:**
  - **SOC Readiness:** Accurate foundational knowledge prevents analysts from confusing Layer 2 ARP poisoning, Layer 3 routing drops, and Layer 7 DNS issues during incident triage.

---

## Wireshark Practical Findings (ARP Summary)

| Field | ARP Request (Observed) | ARP Reply (Observed) |
| --- | --- | --- |
| **Opcode** | `Request` | `Reply` |
| **Sender IP** | `<LOCAL_HOST_IP>` | `<GATEWAY_IP>` |
| **Sender MAC** | `<REDACTED_MAC>` (Host MAC) | `<ROUTER_MAC>` (Router MAC from `ip neigh`) |
| **Target IP** | `<GATEWAY_IP>` | `<LOCAL_HOST_IP>` |
| **Transmission Type** | Broadcast (all hosts on LAN) | Usually Unicast (back to requester) |

**Key Takeaways:**
- **ARP Request is broadcast:** Every host on the local subnet hears the request for `<GATEWAY_IP>`'s MAC address.
- **ARP Reply is usually unicast:** Only the owner of `<GATEWAY_IP>` responds directly to `<LOCAL_HOST_IP>` with its MAC address (`<ROUTER_MAC>`).
- **Local IPv4-to-MAC mapping:** ARP translates local IPv4 addresses into Layer 2 MAC addresses so frames can traverse Ethernet/Wi-Fi.
- **Security risk (ARP spoofing / MITM):** Without authentication, forged ARP Replies can poison a victim's ARP cache (and the router's cache), allowing an attacker to intercept, modify, or drop traffic in a **Man-in-the-Middle (MITM)** position.

---

## Important Networking Concepts Learned

1. **OSI 7-Layer Model:** Conceptual model separating networking into 7 layers — Physical (1), Data Link (2), Network (3), Transport (4), Session (5), Presentation (6), and Application (7).
2. **TCP/IP 4-Layer Model:** Practical internet suite model — Network Interface / Link (1), Internet (2), Transport (3), and Application (4).
3. **IPv4 and MAC Addresses:** IPv4 is a logical Layer 3 address used for end-to-end routing across networks; a MAC address is a 48-bit Layer 2 hardware address (`lladdr`) used for frame delivery on a local link.
4. **Private and Public IP Addresses:** Private RFC 1918 ranges (such as `192.168.0.0/16`, `172.16.0.0/12`, `10.0.0.0/8`) are used inside local networks and are not directly routable on the public internet without NAT; public IPs (like `8.8.8.8` or `142.250.202.142`) are globally routable.
5. **Loopback Address:** `127.0.0.1` (`lo`) routes traffic internally within the local host without touching physical network hardware—ideal for testing the local TCP/IP stack.
6. **Default Gateway:** The local router IP (`<GATEWAY_IP>`) that receives packets destined for IP addresses outside the host's local subnet.
7. **Subnet and Routing:** A subnet (e.g., `<LOCAL_SUBNET>/24`) defines which hosts are directly reachable at Layer 2; `ip route` directs local subnet traffic directly onto the link and sends remote traffic `via <GATEWAY_IP>`.
8. **ICMP and `ping`:** ICMP provides network diagnostics and error reporting; `ping` sends ICMP Echo Requests and measures Echo Reply RTT, packet loss, sequence numbers, and TTL.
9. **DNS Resolution:** Translates human-readable domain names (e.g., `google.com`) into IPv4/IPv6 addresses using configured resolvers (`/etc/resolv.conf`).
10. **Traceroute and Hops:** Maps each Layer 3 router ("hop") along the path to a destination by incrementing packet TTL values and recording RTTs (`*` indicates a timed-out probe).
11. **ARP and Neighbor Discovery:** Resolves local IPv4 addresses into MAC addresses and tracks neighbor reachability states (`REACHABLE`, `STALE`, `DELAY`, `PROBE`, `FAILED`) in the kernel neighbor table (`ip neigh`).
12. **DNS vs. ARP vs. Routing:**
    - **DNS** maps **domain name → IP address** (e.g., `google.com` → `142.250.202.142`).
    - **Routing** decides **where to send the IP packet next** (direct on local subnet vs. via `<GATEWAY_IP>`).
    - **ARP** maps **local next-hop IPv4 address → MAC address** (`<GATEWAY_IP>` → `<ROUTER_MAC>`) for Layer 2 delivery.
13. **Wireshark Packet Analysis:** Captures and decodes live network frames down to individual protocol headers (such as Ethernet, ARP opcodes, sender/target IP and MAC fields) to verify actual wire behavior.

---

## Knowledge Assessment Results

- **ARP gateway MAC question:** Correct after revision
- **ARP broadcast question:** Correct
- **`lladdr` meaning:** Correct
- **ARP spoofing purpose:** Correct
- **DNS domain-to-IP question:** Correct
- **ARP Assessment Score:** **`3/3`**

---

## Day 1 Checklists

### Personal Day 1 Practical Learning Session — COMPLETED (16/16)
- [x] 1. Inspect network interfaces (`ip addr`)
- [x] 2. Test loopback connectivity and ICMP (`ping -c 4 127.0.0.1`)
- [x] 3. Inspect RX/TX statistics, errors, and drops (`ip -s link`)
- [x] 4. Inspect routing table, default gateway, and subnets (`ip route`)
- [x] 5. Test local router connectivity (`ping -c 4 <GATEWAY_IP>`)
- [x] 6. Test external IP connectivity (`ping -c 4 8.8.8.8`)
- [x] 7. Perform DNS hostname resolution (`getent hosts google.com`)
- [x] 8. Perform IPv4 DNS resolution (`getent ahostsv4 google.com`)
- [x] 9. Inspect DNS resolver configuration (`cat /etc/resolv.conf`)
- [x] 10. Check traceroute installation (`which traceroute`)
- [x] 11. Perform network path analysis (`traceroute -4 -m 12 -w 2 8.8.8.8`)
- [x] 12. Inspect ARP neighbor table (`ip neigh`)
- [x] 13. Learn ARP neighbor states (`REACHABLE`, `STALE`, `DELAY`, `PROBE`, `FAILED`)
- [x] 14. Analyze ARP Request in Wireshark
- [x] 15. Analyze ARP Reply in Wireshark
- [x] 16. Complete Day 1 networking and ARP knowledge assessment (`3/3` on ARP)

### Original Challenge Requirements (`Day 1-7: Network+` in `README.md` / `learn.md`) — PENDING
- [ ] Watch videos from Professor Messer's N10-009 Playlist (`README.md` / `learn.md`)
- [ ] Complete any remaining related Network+ practice questions or exercises from the original challenge playlist
