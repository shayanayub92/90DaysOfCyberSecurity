# Day 3 — CompTIA Network+ N10-009: OSI Model, Networking Devices, and Networking Functions

- **Date:** 2026-12-15
- **Study Mode:** Video Study & Theory + Knowledge Quiz *(No new hands-on terminal labs executed in this session)*
- **Learning Resource:** Professor Messer — [CompTIA Network+ N10-009 Playlist](https://www.youtube.com/playlist?list=PLG49S3nxzAnl_tQe3kvnmeMid0mjF8Le8)
- **Target Career Path:** Security Automation Engineer
- **Personal Day 3 Learning Status:** **COMPLETED** (Theory, Career Relevance, Conceptual Automation Design & Quiz: `4/5` / `80%`)
- **Original Challenge Requirement (`Day 1-7: Network+`):** **IN PROGRESS** — Studied Day 3 topics from Professor Messer's N10-009 Playlist; remaining playlist videos and exercises continue in upcoming sessions.

> **Privacy & Accuracy Note:** No real private IP addresses, MAC addresses, or personal network details are included in this document. All examples and the Python log-monitoring scenario below are conceptual/illustrative examples used to explain how networking fundamentals apply to security automation; no new terminal labs were executed on Day 3.

---

## Day 3 Summary

On Day 3, I studied core **CompTIA Network+ (N10-009)** concepts using Professor Messer's video playlist, focusing on how networks are structured, which devices move and protect traffic, and which core services keep modern networks running. Specifically, I covered the **7-layer OSI Model**, key **networking devices** (Router, Switch, Firewall, Wireless Access Point), and essential **networking functions** (VPN, DNS, DHCP, NAT, QoS, CDN). I also mapped every concept to practical **Security Automation Engineer** workflows—including SOC triage, Wireshark, Nmap, Wazuh, and Python scripting—and completed a 5-question knowledge quiz with a score of **4/5 (80%)**, reviewing one misconception around **NAT vs. DNS**.

---

## 1. Topics Studied (Professor Messer — Network+ N10-009)

### 1.1 The OSI Model (7 Layers and Responsibilities)

The **OSI (Open Systems Interconnection) Model** breaks network communication into **7 distinct layers**. Dividing networking into layers makes it easier to build interoperable hardware/software, troubleshoot connectivity problems, and pinpoint where a security incident or attack is happening.

| Layer | Name | Common Data Unit / Addressing | Core Responsibility | Beginner-Friendly Example |
| :---: | :--- | :--- | :--- | :--- |
| **7** | **Application** | Data / Message | Network services used directly by applications and users | Browser loading a site via HTTP/HTTPS; DNS queries |
| **6** | **Presentation** | Data (Formatted / Encrypted) | Data formatting, encoding, compression, and encryption | TLS/SSL encryption, JSON/UTF-8 character encoding |
| **5** | **Session** | Data / Session | Establishing, managing, and tearing down sessions between hosts | Keeping a login or RPC communication session open |
| **4** | **Transport** | Segment (TCP) / Datagram (UDP) | End-to-end process delivery using **ports**, reliability (TCP), or speed (UDP) | TCP port `443` (HTTPS), UDP port `53` (DNS) |
| **3** | **Network** | Packet / IP Address | Logical addressing and **routing** packets across different networks | IPv4/IPv6 addresses; a router forwarding packets between subnets |
| **2** | **Data Link** | Frame / MAC Address | Local network delivery between directly connected nodes | Ethernet switch forwarding frames using MAC addresses; ARP |
| **1** | **Physical** | Bits (`0`s and `1`s) | Transmitting raw electrical, optical, or radio signals | Ethernet cables, fiber optics, Wi-Fi radio waves, NICs |

**Key Takeaway:** When troubleshooting or investigating an alert, moving step-by-step through the OSI layers (e.g., Layer 1 link → Layer 2 MAC/ARP → Layer 3 IP routing → Layer 4 TCP/UDP port → Layer 7 application protocol) prevents guesswork.

---

### 1.2 Networking Devices

#### 1. Router (Layer 3)
- **What it does:** Connects **different IP networks (subnets)** together—for example, your home or office LAN to the internet—and forwards IP packets toward their destination using a routing table.
- **How it works:** Inspects the destination **Layer 3 IP address** in each packet and chooses the best next hop. Acts as the **default gateway** when local devices need to reach external networks.
- **Example:** When a workstation on `10.10.10.0/24` sends traffic to a public web server, the router forwards that packet out toward the ISP instead of keeping it inside the local LAN.

#### 2. Switch (Layer 2)
- **What it does:** Connects multiple wired devices within the **same local area network (LAN)** (PCs, servers, printers, APs).
- **How it works:** Learns which **Layer 2 MAC addresses** live on each physical switch port (stored in a MAC address table) and forwards frames only to the intended destination port rather than flooding every port.
- **Example:** When Host A sends a frame to Host B on the same office subnet, the switch looks up Host B's MAC address and delivers the frame directly across the LAN without involving a router.

#### 3. Firewall (Network Security Boundary)
- **What it does:** Monitors and filters incoming and outgoing network traffic according to security rules (allow, block/drop, or alert).
- **How it works:** Examines attributes such as source/destination IP addresses, TCP/UDP ports, connection state (stateful inspection), and, on Next-Generation Firewalls (NGFW), Layer 7 applications/signatures.
- **Example:** A firewall rule allows outbound HTTPS (`443/tcp`) from internal workstations while blocking unsolicited inbound SSH (`22/tcp`) from the internet and logging every denied attempt.

#### 4. Wireless Access Point (AP)
- **What it does:** Bridges wireless Wi-Fi clients onto the wired Ethernet LAN so laptops and mobile devices can reach local resources and the internet.
- **How it works:** Broadcasts wireless network names (SSIDs), manages Wi-Fi authentication/encryption (e.g., WPA2/WPA3), and passes frames between radio clients and the connected switch.
- **Example:** In an office, multiple ceiling-mounted APs connect back to a switch so employees can roam across rooms while staying on the corporate network.

---

### 1.3 Networking Functions

#### 1. VPN (Virtual Private Network)
- **What it does:** Creates an **encrypted tunnel** across an untrusted public network (like the internet) so remote users or branch offices can securely access internal networks.
- **Why it matters:** Protects confidentiality and integrity of traffic in transit and enforces authentication before granting access to private resources.
- **Example:** A remote engineer connects via VPN from a hotel Wi-Fi network so all traffic to internal company servers is encrypted.

#### 2. DNS (Domain Name System)
- **What it does:** Translates human-friendly **domain names** (such as `example.com`) into machine-routable **IP addresses**.
- **Why it matters:** Without DNS, users and applications would have to memorize IP addresses for every service; almost every network connection begins with a DNS query.
- **Example:** Typing `portal.company.local` triggers a DNS query that returns the server's IP address before the browser opens a TCP connection.

#### 3. DHCP (Dynamic Host Configuration Protocol)
- **What it does:** Automatically assigns IP configuration settings to devices when they join a network—including an **IP address**, **subnet mask**, **default gateway**, and **DNS server**.
- **Why it matters:** Eliminates manual IP errors and conflicts on dynamic networks while tracking which device held which IP during a lease window.
- **Example:** When a laptop connects to office Wi-Fi, the DHCP server leases it an available IP for 24 hours along with the gateway and DNS server addresses.

#### 4. NAT (Network Address Translation)
- **What it does:** Translates **private (RFC 1918) IP addresses** used inside a local network into **public IP addresses** when traffic travels onto the internet (and translates replies back).
- **Why it matters:** Conserves limited public IPv4 addresses and hides internal host IP structures from direct external visibility.
- **Example:** Dozens of internal hosts (`10.0.0.x` or `192.168.1.x`) share a single public IP address at the perimeter router/firewall when browsing external websites.

#### 5. QoS (Quality of Service)
- **What it does:** Prioritizes certain types of network traffic over others so time-sensitive data performs reliably even when links are congested.
- **Why it matters:** Prevents bulk file downloads or backups from starving latency-sensitive traffic.
- **Example:** An enterprise router gives VoIP voice calls and real-time security log forwarding higher priority than large software updates.

#### 6. CDN (Content Delivery Network)
- **What it does:** Uses a globally distributed network of edge servers to cache and serve web content closer to end users.
- **Why it matters:** Improves website speed/availability, reduces load on the origin server, and helps absorb volumetric traffic spikes or DDoS attacks.
- **Example:** A user in Asia loads static images from a nearby regional CDN edge node instead of waiting for every request to cross the globe to the origin server.

---

## 2. Career Relevance — Security Automation Engineer

Understanding these foundational networking concepts is essential for my target role as a **Security Automation Engineer**, where I will write scripts, build detection pipelines, and automate incident response across SOC and network infrastructure tools.

### Concept-to-Career Mapping

| Concept | Relevance to Security Automation Engineer |
| :--- | :--- |
| **OSI Model** | Structures packet/log analysis and speeds up troubleshooting by isolating whether an incident is Layer 2 (ARP spoofing), Layer 3 (IP routing/scanning), Layer 4 (port brute force), or Layer 7 (web/DNS abuse). |
| **Router** | Explains how traffic crosses between internal subnets, DMZs, and external networks—critical when automating path validation, egress filtering checks, or network segmentation alerts. |
| **Switch** | Clarifies how MAC addresses, CAM/MAC tables, and LAN broadcasts work—essential for investigating lateral movement, rogue devices, or automated switch-port isolation workflows. |
| **Firewall** | Central telemetry source for automation: scripts ingest allow/deny firewall logs, detect brute-force or scan spikes, and can trigger automated blocklists or enrichment tickets. |
| **VPN** | Helps distinguish legitimate remote worker access from anomalous logins (e.g., impossible travel, brute-force attempts against VPN gateways, or split-tunnel policy gaps). |
| **DNS** | One of the richest threat-hunting signals: automation scripts query threat intel feeds on suspicious domains, detect Domain Generation Algorithms (DGAs), or flag DNS tunneling. |
| **DHCP** | Critical for **asset attribution** in automation: firewall/IDS logs show an internal IP at a specific timestamp, and DHCP lease logs map that IP back to the exact MAC address and hostname. |
| **NAT** | Prevents false conclusions in log correlation—automation must account for whether an external alert IP represents a single NAT gateway shared by hundreds of internal users or a specific internal endpoint. |
| **QoS** | Helps recognize traffic shaping vs. network degradation, and ensures automated security telemetry (like SIEM forwarding) is not dropped during high bandwidth usage or DoS events. |
| **CDN** | Essential when investigating web alerts: external server IPs or client-facing proxy IPs may belong to a CDN edge rather than the origin server or actual attacker unless `X-Forwarded-For` / edge logs are inspected. |

### Practical Relevance Across Security Tools & Workflows

- **SOC Analyst Work:** Triage alerts faster by knowing which device generates which log—firewall deny logs (Layer 3/4), DNS resolver logs (Layer 7), DHCP lease logs (IP-to-MAC attribution), and VPN auth logs.
- **Network Security:** Design and audit segmentation (routers/VLANs/firewalls), control wireless entry points (APs), and reduce exposed attack surfaces behind NAT and perimeter firewalls.
- **Wireshark Analysis:** Filter and decode captured packets accurately by OSI layer—reading Ethernet MAC headers (Layer 2), IPv4/IPv6 routing headers (Layer 3), TCP flags/ports (Layer 4), and DNS/HTTP payloads (Layer 7).
- **Nmap:** Understand *why* Nmap behaves differently across networks—ARP/Layer 2 discovery works on a local switch segment, whereas scanning across a router/firewall tests Layer 3 routing and Layer 4 TCP/UDP port filtering (`open`, `closed`, `filtered`).
- **Wazuh (SIEM / XDR):** Correlate firewall, DNS, DHCP, and VPN logs inside Wazuh rules; write decoders and automated Active Response actions (e.g., temporarily blocking an offending IP at the firewall after repeated failed attempts).
- **Python Security Automation:** Build reliable scripts that parse logs, normalize IP/port fields, exclude internal RFC 1918 or trusted CDN ranges, enrich suspicious IPs/domains via APIs, correlate DHCP leases, and send structured alerts to Slack, email, or a SIEM.

---

## 3. Practical Security Automation Example (Conceptual)

> **Note:** This is a conceptual engineering example showing how Day 3 networking fundamentals directly support a real-world Security Automation Engineer project (not an exercise executed in a terminal yet).

### Scenario: Python Firewall Log Monitoring & Alerting Script

A **Python-based network monitoring script** can continuously or periodically analyze firewall logs, identify suspicious source IP addresses, detect repeated connection attempts, and generate security alerts.

### How Networking Fundamentals Make This Automation Possible

1. **Firewall Logs & OSI Layers (Layers 3, 4, and 7):**
   - Firewall logs record key fields per event: timestamp, action (`ALLOW` / `DENY`), source IP, destination IP, protocol (`TCP`/`UDP`), and destination port.
   - Knowing the OSI model lets the script distinguish normal Layer 7 web traffic (`443/tcp`) from suspicious Layer 4 probing (e.g., an external IP hitting `22/tcp`, `3389/tcp`, and `445/tcp` sequentially).
2. **Identifying Suspicious Source IPs & NAT Awareness:**
   - Using RFC 1918 and subnet logic, the Python script can separate **external public source IPs** from **internal private IPs** and avoid accidentally blacklisting an internal NAT gateway or trusted CDN edge IP.
3. **Detecting Repeated Connection Attempts (Brute Force / Port Scans):**
   - By grouping `DENY` or connection events by `(source_ip, destination_port)` within a time window (for example, 20+ blocked attempts in 60 seconds), the script identifies brute-force login attempts or automated scanners.
4. **Enriching Alerts with DNS & DHCP Context:**
   - If the target or source involves a domain lookup, DNS knowledge helps the script check reverse DNS or correlate suspicious outbound domains.
   - If the suspicious source is an internal IP, correlating with DHCP lease data identifies which MAC address/hostname held that IP at the time of the alert.
5. **Generating Actionable Security Alerts:**
   - Instead of noisy raw log lines, the script outputs structured alerts containing the suspicious IP, targeted port/service, attempt count, time window, and recommended next step (e.g., SOC review or automated firewall block rule).

---

## 4. Day 3 Quiz Results

- **Total Questions:** 5
- **Correct Answers:** 4
- **Incorrect Answers:** 1
- **Score:** **80%** (`4/5`)

### Question-by-Question Review

1. **Nmap open TCP port identification — Layer 4 (Transport):** **Correct**
   - TCP and UDP ports operate at Layer 4 (Transport Layer) of the OSI model.
2. **Switch forwards frames using MAC addresses:** **Correct**
   - Ethernet switches operate at Layer 2 (Data Link) and use MAC address tables to forward frames on a LAN.
3. **Router forwards packets between different IP networks:** **Correct**
   - Routers operate at Layer 3 (Network) and route IP packets across distinct subnets/networks.
4. **Typical Ethernet switch primarily performs routing between IP networks (`False`):** **Correct**
   - A standard Layer 2 switch forwards frames within the same LAN using MAC addresses; routing between different IP networks is a Layer 3 router function.
5. **DNS and DHCP functions:** **Incorrect** *(Partial selection error)*
   - I selected the correct statements for **DNS** and **DHCP**, **but also incorrectly selected that NAT resolves domain names to IP addresses**.

### Mistake Breakdown (DNS vs. DHCP vs. NAT)

- **DNS (Domain Name System):** Resolves human-readable **domain names into IP addresses** (for example, `example.com` → public IP address).
- **DHCP (Dynamic Host Configuration Protocol):** **Automatically assigns IP configuration** (IP address, subnet mask, default gateway, DNS server) to hosts on a network.
- **NAT (Network Address Translation):** **Translates network IP addresses** (typically private RFC 1918 IPs to a public IP and back) at a router or firewall—**it does NOT resolve domain names**.

---

## 5. Day 3 Completion Checklist

### Personal Day 3 Learning Session — COMPLETED
- [x] Watch/study Day 3 CompTIA Network+ N10-009 topics from Professor Messer's playlist (OSI Model, Networking Devices, Networking Functions)
- [x] Document all 7 OSI layers and their responsibilities with beginner-friendly examples
- [x] Document Networking Devices: Router, Switch, Firewall, and Wireless Access Point (AP)
- [x] Document Networking Functions: VPN, DNS, DHCP, NAT, QoS, and CDN
- [x] Map all 10 concepts to Security Automation Engineer career relevance (SOC Analyst, network security, Wireshark, Nmap, Wazuh, Python security automation)
- [x] Document the conceptual Python firewall log monitoring & alerting example
- [x] Complete the 5-question Day 3 quiz (`4/5` — `80%`) and document the NAT vs. DNS correction

### Original Challenge Requirements (`Day 1-7: Network+` in `README.md` / `learn.md`) — IN PROGRESS
- [ ] Finish remaining videos from Professor Messer's N10-009 Playlist (`README.md` / `learn.md`)
- [ ] Complete any remaining related Network+ practice questions or exercises from the original challenge playlist
