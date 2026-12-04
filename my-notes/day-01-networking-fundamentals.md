# Day 1 — Networking Fundamentals (Kali Linux)

- **Date:** 2026-12-04
- **Environment:** Kali Linux (`wlan0`)
- **Status:** IN PROGRESS
- **Completed Exercises:** 11
- **Next Task:** Inspect ARP and neighbor table using `ip neigh`

---

## Summary

Today's session built a practical, command-line foundation in host networking—moving step-by-step from inspecting local network interfaces and link statistics, testing the local TCP/IP stack, identifying the default gateway, verifying local router and external internet reachability, checking DNS resolution and resolver settings, and tracing the multi-hop path to an external public IP (`8.8.8.8`).

*(Note: Personal local IP addresses, MAC addresses, and ISP-identifying router hops have been redacted in this public document for security and privacy.)*

---

## Practical Exercises & Outputs

### Exercise 1: Inspect Network Interfaces

**Command:**
```bash
ip addr
```

**Explanation:** Lists every network interface on the Linux host, its link state, Layer 2 hardware (MAC) address, and Layer 3 IPv4/IPv6 addresses.

**Observed Interfaces:**
1. **`lo` (Loopback)**
   - **IPv4 Address:** `127.0.0.1`
   - **Role:** Virtual interface used for internal communication within the same machine.
2. **`wlan0` (Wi-Fi)**
   - **IPv4 Address:** `<LOCAL_HOST_IP>/24` (private RFC 1918 LAN IP)
   - **MAC Address:** `<REDACTED_MAC>`
   - **Role:** Active wireless interface; also has an IPv6 link-local (`fe80::...`) address.
3. **`docker0` (Docker Bridge)**
   - **IPv4 Address:** `172.17.0.1/16` (default Docker virtual bridge subnet)
   - **State:** Currently link `DOWN`.

**What I Learned:**
- Difference between an **IP address** (logical Layer 3 address used for routing) and a **MAC address** (hardware Layer 2 address used on the local network segment).
- Purpose of physical (`wlan0`) and virtual (`lo`, `docker0`) network interfaces.
- Loopback (`127.0.0.1`) behavior.
- Basics of the **OSI model (7 layers)** and **TCP/IP model (4 layers)**.

**Cybersecurity Relevance:**
- **SOC Analysis:** Helps analysts verify which interface and IP generated log events and spot unauthorized virtual/tunnel interfaces (`tun0`, rogue bridges).
- **Penetration Testing:** Essential first step to confirm your attack interface and local IP before running scans or listeners.
- **Security Automation:** Scripts parse `ip addr` to dynamically determine local interface details.

---

### Exercise 2: Test Local Connectivity (Loopback)

**Command:**
```bash
ping -c 4 127.0.0.1
```

**Explanation:** Sends 4 (`-c 4`) ICMP Echo Request packets to the loopback address (`127.0.0.1`) and waits for ICMP Echo Replies. On Linux, `-c` stops `ping` after a fixed packet count instead of running indefinitely.

**Actual Result:**
- 4 packets transmitted, 4 packets received, **0% packet loss**
- Average latency: **`0.040 ms`**
- TTL: **`64`**

**What I Learned:**
- `ping` uses **ICMP** Echo Request and Echo Reply messages.
- `127.0.0.1` tests only the local machine's TCP/IP stack—traffic does not leave the host.
- **ICMP sequence numbers** identify each packet to detect loss or reordering.
- **TTL (Time To Live)** prevents packets from circulating endlessly on a network.

**Cybersecurity Relevance:**
- **SOC & Incident Triage:** Isolates local OS networking issues from physical link, switch, or firewall failures.
- **Penetration Testing:** Default OS TTL values (such as `64` for Linux) help with passive OS fingerprinting and detecting routing anomalies.

---

### Exercise 3: Inspect Network Interface Statistics

**Command:**
```bash
ip -s link
```

**Explanation:** Shows Layer 2 interface status and traffic statistics (`-s`), including transmitted/received packet counts, byte volumes, errors, dropped packets, and MTU.

**Actual Results:**
- **`lo`:** RX `16,352` packets | TX `16,352` packets | RX/TX errors: `0` | RX/TX dropped: `0`
- **`wlan0`:** RX `133,303` packets (`152,276,156` bytes / ~152.3 MB) | TX `76,832` packets (`35,084,915` bytes / ~35.1 MB) | RX/TX errors: `0` | RX/TX dropped: `0`
- **`docker0`:** RX `0` packets | TX `0` packets | State: `DOWN`, `NO-CARRIER` | TX dropped: `2`

**What I Learned:**
- **RX** = received traffic; **TX** = transmitted traffic.
- How to read packet counts, byte counters, errors, and dropped packets.
- **MTU (Maximum Transmission Unit)** defines the largest frame payload an interface can transmit without fragmentation.
- Virtual interfaces (like `docker0`) still appear in link statistics even when down.

**Cybersecurity Relevance:**
- **SOC Analysis:** Unusual spikes in `TX` bytes can indicate data exfiltration or malware beaconing, while rising drops/errors can reflect congestion or DoS activity.
- **Security Automation:** Baselines and monitoring scripts track interface counters for anomalous traffic surges.

---

### Exercise 4: Identify Default Gateway

**Command:**
```bash
ip route
```

**Explanation:** Displays the kernel's routing table so you can see where local subnet traffic stays and which gateway handles external traffic.

**Actual Output (sanitized):**
```text
default via <GATEWAY_IP> dev wlan0 proto dhcp src <LOCAL_HOST_IP> metric 600
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
<LOCAL_SUBNET>/24 dev wlan0 proto kernel scope link src <LOCAL_HOST_IP> metric 600
```

**What I Learned:**
- Identified the **default gateway** (`<GATEWAY_IP>`), active host IP (`<LOCAL_HOST_IP>`), interface (`wlan0`), and local `/24` subnet.
- **DHCP** (`proto dhcp`) automatically assigned the host's IP and default route.
- Docker maintains a separate private network (`172.17.0.0/16`) on `docker0`.

**Cybersecurity Relevance:**
- **SOC Analysis:** Inspecting the routing table detects malicious route injection, rogue gateways, or unexpected VPN tunnels hijacking the `default` route.
- **Penetration Testing:** Identifying the gateway and local subnet defines the local network scope for discovery.

---

### Exercise 5: Test Router (Default Gateway) Connectivity

**Command:**
```bash
ping -c 4 <GATEWAY_IP>
```

**Explanation:** Sends 4 ICMP Echo Requests to the local default gateway over Wi-Fi (`wlan0`) to confirm Layer 3 communication on the local network.

**Actual Result:**
- 4 packets transmitted, 4 packets received, **0% packet loss**
- Latency: min **`1.409 ms`**, avg **`2.565 ms`**, max **`3.138 ms`**
- TTL: **`64`**

**What I Learned:**
- My Kali Linux machine successfully communicates with its default gateway.
- Latency over Wi-Fi (`~2.5 ms`) is higher than local loopback (`0.040 ms`), reflecting real wireless transmission.

**Cybersecurity Relevance:**
- **SOC & Troubleshooting:** Confirms local LAN connectivity is working before investigating upstream ISP or firewall blocks.
- **Penetration Testing:** Verifies reachability to the gateway (noting that some hardened routers drop ICMP even when online).

---

### Exercise 6: Test External Internet Connectivity

**Command:**
```bash
ping -c 4 8.8.8.8
```

**Explanation:** Sends 4 ICMP Echo Requests directly to a public IP (`8.8.8.8`, Google Public DNS) to test external internet routing without depending on DNS.

**Actual Result:**
- 4 packets transmitted, 4 packets received, **0% packet loss**
- Latency: min **`38.658 ms`**, avg **`40.107 ms`**, max **`40.692 ms`**
- TTL: **`115`**

**What I Learned:**
- My machine can reach external public IP addresses across the internet.
- External latency (`~40 ms`) is much higher than LAN latency (`~2.5 ms`) because packets cross multiple routers.

**Cybersecurity Relevance:**
- **SOC & Incident Response:** Pinging `8.8.8.8` isolates **internet routing failure** from **DNS failure**—if `8.8.8.8` works but hostnames fail, DNS is the broken layer.
- **Penetration Testing:** Checks whether an internal host has outbound internet/ICMP egress past perimeter firewalls.

---

### Exercise 7: Test DNS Resolution

**Command:**
```bash
getent hosts google.com
```

**Explanation:** Uses the system's Name Service Switch (`NSS`) and DNS resolver to look up a hostname (`google.com`), matching how standard Linux applications resolve domains.

**Actual Output:**
```text
2a00:1450:4019:810::200e google.com
```

**What I Learned:**
- DNS hostname resolution works and returned an **IPv6** address for `google.com`.
- DNS maps human-readable domain names to IP addresses.

**Cybersecurity Relevance:**
- **SOC Analysis:** DNS logs are critical for spotting malware Command & Control (C2) domains, DGA (Domain Generation Algorithm) traffic, and DNS tunneling.
- **Penetration Testing:** Knowing whether a host prefers IPv6 or IPv4 answers helps avoid blind spots during recon and payload delivery.

---

### Exercise 8: Test IPv4 DNS Resolution

**Command:**
```bash
getent ahostsv4 google.com
```

**Explanation:** Queries specifically for IPv4 addresses (`ahostsv4`) associated with `google.com`, showing each supported socket type.

**Actual Output:**
```text
142.250.202.142 STREAM google.com
142.250.202.142 DGRAM
142.250.202.142 RAW
```

**What I Learned:**
- IPv4 DNS resolution works (`142.250.202.142`).
- Contrasted IPv4 vs. IPv6 resolution.
- `STREAM` (TCP-style), `DGRAM` (UDP-style), and `RAW` represent **socket types**, not three separate IP addresses.

**Cybersecurity Relevance:**
- **Security Automation & Pentesting:** Scripts and scanners often force IPv4 lookups when targeting IPv4-only services or configuring sockets.

---

### Exercise 9: Inspect DNS Configuration

**Command:**
```bash
cat /etc/resolv.conf
```

**Explanation:** Displays the Linux DNS resolver configuration file to see which nameserver IP(s) the system sends DNS queries to.

**Actual Output (sanitized):**
```text
# Generated by NetworkManager
nameserver <GATEWAY_IP>
```

**What I Learned:**
- `NetworkManager` manages `/etc/resolv.conf` automatically.
- Kali sends DNS queries to the local router (`<GATEWAY_IP>`), which can forward them to an upstream DNS resolver.

**Cybersecurity Relevance:**
- **SOC & Incident Response:** Checking `/etc/resolv.conf` helps detect **DNS hijacking** (e.g., a rogue DHCP server or malware changing `nameserver` to a malicious DNS server).
- **Penetration Testing:** On corporate/Active Directory networks, `/etc/resolv.conf` often reveals internal Domain Controller / DNS server IPs.

---

### Exercise 10: Check Traceroute Installation

**Command:**
```bash
which traceroute
```

**Explanation:** Checks whether `traceroute` is installed and prints the binary location found in `$PATH`.

**Actual Output:**
```text
/usr/sbin/traceroute
```

**What I Learned:**
- `traceroute` is already installed on Kali Linux at `/usr/sbin/traceroute`.

**Cybersecurity Relevance:**
- **Security Automation:** Checking binary availability (`which` / `command -v`) prevents script failures across different Linux environments.

---

### Exercise 11: Trace Network Route to Google DNS

**Command:**
```bash
traceroute -4 -m 12 -w 2 8.8.8.8
```

**Explanation:** Maps each router hop toward `8.8.8.8` by sending probes with increasing TTL values (`-4` forces IPv4, `-m 12` caps max hops at 12, `-w 2` sets a 2-second wait timeout).

**Actual Output (local & ISP hops sanitized):**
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

**What I Learned:**
- Reached `dns.google (8.8.8.8)` at **hop 9**.
- Hop 1 is the local router; hops 2–3 use `10.0.0.0/8` private addresses inside ISP/carrier infrastructure; hops 4–9 traverse public ISP and Google backbone infrastructure.
- Multiple IPs at a single hop reflect load-balanced routing paths.
- A `*` (as seen on one probe at hop 8) means no reply arrived before timeout—often due to ICMP rate-limiting, not necessarily a network outage.
- Understood **network hops**, **TTL-based discovery**, and **round-trip time (RTT)**.

**Cybersecurity Relevance:**
- **SOC & Network Analysis:** Helps pinpoint where traffic is filtered, rerouted, or experiencing latency along a path.
- **Penetration Testing:** Reveals perimeter hops, NAT boundaries, and filtering devices between the tester and a target network.

---

## Day 1 Checklist

### Completed (11 Exercises)
- [x] Exercise 1: Inspect network interfaces (`ip addr`)
- [x] Exercise 2: Test loopback connectivity and understand ICMP output (`ping -c 4 127.0.0.1`)
- [x] Exercise 3: Inspect interface statistics (`ip -s link`)
- [x] Exercise 4: Identify default gateway and routing table (`ip route`)
- [x] Exercise 5: Test router connectivity (`ping -c 4 <GATEWAY_IP>`)
- [x] Exercise 6: Test external IP connectivity (`ping -c 4 8.8.8.8`)
- [x] Exercise 7: Perform DNS hostname lookup (`getent hosts google.com`)
- [x] Exercise 8: Perform IPv4 DNS lookup (`getent ahostsv4 google.com`)
- [x] Exercise 9: Inspect DNS resolver configuration (`cat /etc/resolv.conf`)
- [x] Exercise 10: Verify `traceroute` installation (`which traceroute`)
- [x] Exercise 11: Trace network path to `8.8.8.8` (`traceroute -4 -m 12 -w 2 8.8.8.8`)

### Pending — Do Not Mark Completed
- [ ] Inspect ARP/neighbor table using `ip neigh`.
- [ ] Learn ARP request and reply process.
- [ ] Understand how IP addresses map to MAC addresses.
- [ ] Complete any remaining Day 1 exercises from the original challenge.
- [ ] Take a Day 1 knowledge assessment.
- [ ] Review and revise networking concepts.
