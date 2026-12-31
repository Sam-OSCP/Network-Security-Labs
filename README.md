# Network Security & Packet Analysis Labs

Hands-on virtual networking and Wireshark packet analysis labs built in GNS3.

## Lab 01: ARP, DHCP & ICMP Packet Analysis (`1stwireshark.pcapng`)
- **Topology:** 2 Virtual PCs (`VPCS`) connected via an Ethernet Switch in GNS3 (`192.168.0.10/24` and `192.168.0.20/24`).
- **Tools Used:** GNS3, Wireshark.
- **Key Observations:**
  - **DHCP Discover (`0.0.0.0` → `255.255.255.255`):** Observed broadcast discovery packets when no DHCP server is present on a Layer 2 switch.
  - **Gratuitous ARP:** Observed Layer 2 MAC address announcements (`00:50:79:66:68:00` and `00:50:79:66:68:01`) and duplicate IP checks upon assigning static IPv4 addresses.
  - **ICMP Echo Request/Reply:** Verified bidirectional Layer 3 reachability (`ping`) with `ttl=64`.


## Lab 02: Hub Traffic Sniffing & Broadcast Eavesdropping (`hub-sniffing-lab.pcapng`)
- **Topology:** 3 Virtual PCs (`PC1`: `192.168.0.10/24`, `PC2`: `192.168.0.20/24`, `PC3`: `192.168.0.30/24`) connected to an Ethernet Hub (`Hub1`) in GNS3.
- **Tools Used:** GNS3, Wireshark.
- **Key Observations:**
  - **Passive Sniffing on `PC3`:** Captured traffic directly on `Hub1 Ethernet2 → PC3 Ethernet0` while `PC1` pinged `PC2`.
  - **Broadcast Flooding:** Observed all 12 `ARP` and `ICMP` packets between `PC1` and `PC2` arriving on `PC3`'s interface, demonstrating why Layer 1 Hubs expose private network traffic to eavesdropping compared to Layer 2 Switches.


## Lab 03: Host-Only Cloud Bridging & Local Discovery Noise Analysis (`host-noise-discovery-lab.pcapng`)
- **Topology:** Virtual PC (`PC1`: `192.168.137.10/24`) connected via an Ethernet Switch (`Switch1`) to a GNS3 `Cloud` node bridged to a VirtualBox Host-Only Adapter (`192.168.56.1`).
- **Tools Used:** GNS3, Wireshark.
- **Key Observations:**
  - **Host Discovery Traffic (`MDNS` & `SSDP`):** Captured live background broadcast chatter from the host adapter (`192.168.56.1`), including `MDNS` (`224.0.0.251`) `_ipp._tcp.local` service queries and `SSDP` (`239.255.255.250`) `M-SEARCH` broadcasts.
  - **Subnet Isolation Diagnosis:** Observed unanswered `ARP` requests from `PC1` (`192.168.137.10`) searching for gateway `192.168.137.1` on the `192.168.56.0/24` bridge—demonstrating how subnet mismatches prevent gateway routing and how Wireshark isolates signal from OS broadcast noise.
