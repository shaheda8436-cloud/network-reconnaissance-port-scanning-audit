# Network Reconnaissance & Port Scanning Audit

Ethical reconnaissance of an **authorized sandbox host** (e.g. Metasploitable 2 on a VirtualBox host-only network) using Nmap and Wireshark.

## Repo layout
- `Network_Recon_Audit_Report.pdf` - final report
- `scans/` - raw Nmap outputs (`-oN` / `-oX`)
- `captures/` - Wireshark `.pcapng` files
- `screenshots/` - Wireshark/Nmap screenshots used in the report

## Scans performed
TCP SYN (`-sS`), UDP (`-sU`), service versioning (`-sV -sC`), OS detection (`-O`).

## Disclaimer
All testing was done on a self-owned, isolated lab. Do not scan systems you do not own or have written permission to test.
