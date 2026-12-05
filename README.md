# cibersecurity_privacy_Lab
Hands-on cybersecurity privacy lab focused on network privacy, anonymity, traffic analysis, DNS security, Tor, SOCKS5 proxies and system hardening using Kali Linux.
# Network Privacy & Anonymity Lab

![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94)
![Virtualization](https://img.shields.io/badge/Virtualization-VirtualBox-blue)
![Category](https://img.shields.io/badge/Category-Cybersecurity-red)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

The **Network Privacy & Anonymity Lab (NPL)** is a practical cybersecurity project focused on studying, implementing, and validating network privacy, anonymous communication, encrypted protocols, traffic analysis, and operational security within a controlled virtualized environment.

This project aims to bridge theoretical cybersecurity concepts and practical experimentation through hands-on activities, technical documentation, and evidence-based analysis.

## Objectives

- Understand network privacy and anonymity principles.
- Study Tor and Onion Routing architecture.
- Implement and analyze SOCKS5 proxies.
- Investigate potential IP and DNS leaks.
- Capture and inspect network traffic.
- Compare encrypted and unencrypted communication protocols.
- Implement firewall policies and network security controls.
- Study Operational Security (OPSEC).
- Automate privacy and security validation.
- Document experimental procedures, findings, and limitations.

## Lab Environment

| Component | Specification |
|---|---|
| Host Operating System | Windows 11 |
| Guest Operating System | Kali Linux |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| Network Mode | NAT (planned) |
| Architecture | x86-64 |
| Allocated RAM | 4 GB (planned) |
| Virtual CPUs | 2 (planned) |

## Network Architecture

    Windows 11 (Host)
          |
    Oracle VirtualBox
          |
    Kali Linux (Guest)
          |
    Virtual Network Interface
          |
    VirtualBox NAT
          |
    Wi-Fi Router
          |
    Internet

The initial architecture will evolve throughout the project as additional privacy and security mechanisms are implemented.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Kali Linux | Cybersecurity environment |
| VirtualBox | Virtualization |
| Tor | Anonymous network communication |
| SOCKS5 | Proxy communication |
| ProxyChains | Proxy-based application routing |
| Torsocks | Tor-based application routing |
| Wireshark | Network packet analysis |
| TCPdump | Command-line packet capture |
| cURL | HTTP/HTTPS requests |
| Dig | DNS investigation |
| nftables | Firewall and traffic filtering |
| OpenSSL | Cryptographic protocol analysis |
| GnuPG | Digital signature verification |
| Python | Security automation |
| Git | Version control |

## Project Roadmap

- [ ] Phase 01 — Environment Setup
- [ ] Phase 02 — System Hardening
- [ ] Phase 03 — Network Reconnaissance
- [ ] Phase 04 — Network Traffic Baseline
- [ ] Phase 05 — Tor and Onion Routing
- [ ] Phase 06 — SOCKS5 Proxy Implementation
- [ ] Phase 07 — DNS Leak Analysis
- [ ] Phase 08 — ProxyChains and Torsocks
- [ ] Phase 09 — Encrypted DNS (DoH and DoT)
- [ ] Phase 10 — Firewall Implementation
- [ ] Phase 11 — Tor Browser and OPSEC
- [ ] Phase 12 — Privacy Audit and Validation
- [ ] Phase 13 — Python Automation
- [ ] Phase 14 — Technical Documentation

## Repository Structure

    network-privacy-lab/
    ├── captures/
    ├── configs/
    ├── docs/
    ├── evidence/
    ├── logs/
    ├── scripts/
    ├── .gitignore
    ├── LICENSE
    └── README.md

Sensitive logs, raw packet captures, credentials, and private network information will not be published.

## Methodology

Each experiment will follow a structured methodology:

1. Theoretical research.
2. Environment preparation.
3. Baseline measurement.
4. Technology implementation.
5. Controlled experimentation.
6. Network traffic analysis.
7. Security validation.
8. Evidence collection.
9. Technical documentation.

## Troubleshooting

### INC-001 — VirtualBox Startup Failure

**Description:** The Kali Linux virtual machine failed during startup due to a VirtualBox process verification error.

**Error codes:**

    0xc0000005
    VERR_SUP_VP_NT_QI_VIRTUAL_MEMORY_ERROR
    rc=-5637

**Resolution:** VirtualBox was updated to version 7.2.22.

**Result:** The Kali Linux virtual machine successfully started.

**Root cause:** Not conclusively identified.

**Status:** Resolved.

## Expected Learning Outcomes

- Network Security
- Network Traffic Analysis
- TCP/IP and DNS
- Linux System Administration
- Virtualization
- Privacy Engineering
- Cryptographic Protocols
- Firewall Management
- Operational Security
- Security Troubleshooting
- Technical Documentation
- Security Automation

## Security Considerations

This laboratory is designed for educational purposes and controlled cybersecurity experimentation.

All experiments will be conducted using authorized environments, public testing services, and controlled network traffic.

The technologies implemented in this project do not guarantee absolute anonymity. Their limitations and potential security risks will be evaluated throughout the experiments.

## Project Status

**Under Development**

The virtual environment is operational. Initial configuration, system validation, and network baseline analysis are currently in progress.

Experimental results and technical evidence will be published as each phase is completed.

## References

- [Kali Linux Documentation](https://www.kali.org/docs/)
- [Oracle VirtualBox](https://www.virtualbox.org/)
- [Tor Project](https://www.torproject.org/)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [nftables Documentation](https://wiki.nftables.org/)
- [RFC 1928 — SOCKS Protocol Version 5](https://www.rfc-editor.org/rfc/rfc1928)
- [RFC 8484 — DNS over HTTPS](https://www.rfc-editor.org/rfc/rfc8484)
- [RFC 7858 — DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858)

## Author

**Enrique Jamir da Silva**

Cyber Defense Student | Cybersecurity | Network Security | Blue Team

- [GitHub](https://github.com/EnriqueJamir)
- [LinkedIn](https://www.linkedin.com/in/enriquejamir/)

## License

This project is intended to be distributed under the MIT License.

---

**Network Privacy & Anonymity Lab — NPL-001**

*Research. Implement. Analyze. Validate.*

Copyright © 2026 Enrique Jamir da Silva.
