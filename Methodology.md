# Methodology – Network Traffic Analysis with Wireshark

## Lab Setup
1. Used Kali Linux with Wireshark installed.
2. Network interface eth0 connected to the lab virtual network.
3. Metasploitable3 VM running in the same subnet.

## NBNS Traffic Capture
1. Opened Wireshark and selected the eth0 interface.
2. Applied the filter: `nbns`.
3. Observed broadcast traffic announcing hostnames on the network.
4. Noted source and destination IPs, number of packets, and repetition.
5. Saved screenshot as NBNS_Capture.png.
6. Documented observations in NBNS_Note.txt.

## ICMP Traffic Capture
1. Applied the filter: `icmp`.
2. Generated traffic from Kali terminal using: `ping 192.168.106.129`.
3. Observed request-reply pattern between source and destination IPs.
4. Saved screenshot as ICMP_Capture.png.
5. Documented observations in ICMP_Note.txt.

## Analysis
- Compared broadcast NBNS traffic and unicast ICMP traffic.
- Identified differences in communication patterns.
- Highlighted potential security implications of broadcast traffic.
