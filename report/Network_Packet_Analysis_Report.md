
# NETWORK PACKET CAPTURING AND ANALYSIS USING WIRESHARK

## 1. Introduction
Network packet capturing is an important technique in cybersecurity used to monitor and analyze network communication. Wireshark is a network protocol analyzer that helps capture and inspect packets transmitted over a network.

## 2. Aim
To capture and analyze network packets using Wireshark in Kali Linux and understand different network protocols.

## 3. Objectives
- Capture live network traffic.
- Analyze TCP and UDP packets.
- Examine DNS queries and responses.
- Capture ICMP Echo Requests and Replies.
- Identify source and destination IP addresses.
- Understand basic network communication.

## 4. Hardware Requirements
- Computer or laptop
- Network connection
- Sufficient RAM and storage

## 5. Software Requirements
- Kali Linux
- Wireshark
- TShark
- Oracle VirtualBox

## 6. Methodology
1. Installed and opened Wireshark.
2. Identified the active network interface eth0.
3. Started live packet capturing.
4. Generated network traffic.
5. Applied display filters.
6. Analyzed packet information.
7. Saved packet captures in PCAPNG format.

## 7. Protocol Analysis

### TCP
Analyzed TCP packets and examined source ports, destination ports and TCP flags.

### UDP
Captured UDP packets and examined port information.

### DNS
Observed domain name queries and DNS communication.

### ICMP
Generated ping requests to 8.8.8.8 and analyzed Echo Request and Echo Reply packets.

## 8. Tools and Filters Used
- tcp
- udp
- dns
- icmp
- tcp.flags.syn == 1

## 9. Results
Successfully captured and saved network traffic in separate PCAPNG files for general, TCP, UDP and ICMP analysis.

The ICMP connectivity test transmitted 10 packets and received 10 packets with 0% packet loss.

## 10. Conclusion
This project provided practical knowledge of network packet capturing and protocol analysis using Wireshark. It improved understanding of network communication, traffic monitoring and basic cybersecurity analysis.

## 11. Disclaimer
This project was performed for educational purposes on an authorized network environment.
