# Network Security & Packet Analysis Labs

Hands-on virtual networking and Wireshark packet analysis labs built in GNS3.

## Lab 01: ARP, DHCP & ICMP Packet Analysis (`1stwireshark.pcapng`)
- **Topology:** 2 Virtual PCs (`VPCS`) connected via an Ethernet Switch in GNS3 (`192.168.0.10/24` and `192.168.0.20/24`).
- **Tools Used:** GNS3, Wireshark.
- **Key Observations:**
  - **DHCP Discover (`0.0.0.0` → `255.255.255.255`):** Observed broadcast discovery packets when no DHCP server is present on a Layer 2 switch.
  - **Gratuitous ARP:** Observed Layer 2 MAC address announcements (`00:50:79:66:68:00` and `00:50:79:66:68:01`) and duplicate IP checks upon assigning static IPv4 addresses.
  - **ICMP Echo Request/Reply:** Verified bidirectional Layer 3 reachability (`ping`) with `ttl=64`.
