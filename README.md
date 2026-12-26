
# Network Packet Capturing and Analysis Using Wireshark

## 1. Project Overview

This project demonstrates network packet capturing and analysis using Wireshark in Kali Linux.

The project focuses on monitoring network traffic and understanding communication protocols used in computer networks.

## 2. Objectives

- Capture live network packets.
- Analyze TCP and UDP protocols.
- Examine DNS queries and responses.
- Monitor ICMP request and reply packets.
- Identify source and destination IP addresses.
- Understand network communication.

## 3. Tools and Technologies

- Kali Linux
- Wireshark
- TShark
- VirtualBox
- Network Protocols

## 4. Protocols Analyzed

### TCP
Analyzed TCP communication, ports, and SYN flags.

### UDP
Captured and examined UDP packets and port information.

### DNS
Observed DNS queries and domain name resolution.

### ICMP
Captured ICMP Echo Request and Echo Reply packets using ping.

## 5. Implementation

1. Installed Wireshark in Kali Linux.
2. Identified the active network interface (eth0).
3. Started live packet capturing.
4. Applied protocol-specific display filters.
5. Generated network traffic for analysis.
6. Saved captured traffic in PCAPNG format.

## 6. Display Filters Used

- tcp
- udp
- dns
- icmp
- tcp.flags.syn == 1

## 7. Project Files

The captures folder contains:
- network_packet_capture.pcapng
- tcp_capture.pcapng
- udp_capture.pcapng
- icmp_capture.pcapng

## 8. Conclusion

This project provided practical experience in network packet capturing and protocol analysis using Wireshark.

It improved understanding of network communication, traffic monitoring, and basic network security analysis.

## 9. Disclaimer

This project is intended for educational purposes and authorized network monitoring only.
