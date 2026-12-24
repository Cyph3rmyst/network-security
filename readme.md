# Network-security

Exploiting network protocols and poorly misconfigured network services. This repository documents the mechanics of network communication, service enumeration, and the development of Python-based tooling to identify and exploit vulnerabilities across network infrastructure.

## Technical Direction

* **Protocol Analysis & Packet Crafting:** Inspecting and manipulating traffic at the transport and application layers (TCP/UDP, HTTP, SMB, DNS, SNMP, SSH) to understand how protocols behave under adversarial inputs.

* **Service Enumeration & Misconfigurations:** Identifying exposed services, default credentials, weak cipher suites, overly permissive shares, and improperly segmented network architectures.

* **Network Exploitation & Lateral Movement:** Studying attack paths such as ARP/DNS spoofing, Man-in-the-Middle (MitM) attacks, relay attacks, and pivoting through compromised hosts.

* **Custom Tooling:** Building lightweight Python scripts for automated scanning, banner grabbing, fuzzing, and proof-of-concept (PoC) exploit delivery against network daemons.


## Core Tooling

* **Scanning & Enumeration:** `nmap`, `masscan`, `netcat`, `enum4linux`, `responder`

* **Packet Analysis & Manipulation:** Wireshark, `tshark`, `tcpdump`, Python (`scapy`, `socket`, `impacket`)

* **Tunneling & Pivoting:** `chisel`, `ligolo-ng`, `ssh` port forwarding, `proxychains`
