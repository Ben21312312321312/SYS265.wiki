mple Network Management Protocol (SNMP) is a standard protocol used for managing and monitoring devices on a network. Devices like routers, switches, servers, and workstations communicate with an SNMP manager using SNMP agents. It primarily operates on UDP port 161 (requests) and 162 (traps).

Key components:

SNMP Manager: Central system that monitors devices.
SNMP Agent: Software running on the managed devices.
Management Information Base (MIB): A database of objects that can be monitored or configured.

1. SNMP Versions
Unfamiliar Concept: Differences between SNMPv1, SNMPv2c, and SNMPv3.
Research Results:

SNMPv1: Basic implementation, lacks security.
SNMPv2c: Adds bulk requests and informs but still lacks encryption.
SNMPv3: Introduces authentication and encryption, significantly improving security.
I learned the importance of using SNMPv3 in secure environments to avoid the risk of plaintext community strings being intercepted.

2. Capturing SNMP Packets with tcpdump
Unfamiliar Concept: How to capture and interpret SNMP traffic using tools like tcpdump.
Research Results:

Command used:
bash
Copy
Edit
sudo tcpdump -i [interface] port 161 -c 10 -A
SNMP uses UDP, so packet capture tools must be configured to filter for UDP traffic on port 161.
Clear text community strings (e.g., public or custom strings like SYS265) are visible in SNMPv2c captures, which is a major security vulnerability.
3. SNMPwalk
Unfamiliar Concept: Using snmpwalk to query SNMP agents.
Research Results:

Command Syntax:
bash
Copy
Edit
snmpwalk -Os -c [community_string] -v[version] [target_ip]
It retrieves all SNMP objects from the target device in a structured tree format.
Learned how to identify specific OIDs (Object Identifiers) for querying particular device data.

Challenges and Solutions
Challenge: Understanding SNMP MIB and OIDs.
Solution: Explored online resources like RFC 1213 for OID structures and mapping device-specific information.

Challenge: Capturing SNMP traffic securely.
Solution: Tested packet captures in a controlled lab environment and ensured firewall configurations were correct.

Challenge: Differentiating between SNMP versions.
Solution: Reviewed RFCs for SNMP and experimented with SNMPv1, SNMPv2c, and SNMPv3 in lab scenarios.

References
Lecture notes on SNMP.
Wireshark and tcpdump documentation.
Official RFCs for SNMP:
RFC 1157 (SNMPv1)
RFC 1901 (SNMPv2c)
RFC 3411 (SNMPv3)
