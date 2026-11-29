# Lab Runbook (do these in order, then fill the PDF)

1. Set up Kali (attacker) + Metasploitable 2 (target), both on one VirtualBox **Host-only** network. Find target IP: `nmap -sn 192.168.56.0/24`
2. Start capture: `sudo tshark -i eth0 -w captures/recon.pcapng` (or Wireshark GUI)
3. Run scans (replace TARGET):
   - `nmap -sn TARGET/24 -oN scans/01_discovery.txt`
   - `sudo nmap -sS -p- -T4 TARGET -oN scans/02_tcp_syn.txt`
   - `sudo nmap -sU --top-ports 100 TARGET -oN scans/03_udp.txt`
   - `sudo nmap -sV -sC -p <open ports> TARGET -oN scans/04_service_version.txt`
   - `sudo nmap -O --osscan-guess TARGET -oN scans/05_os_detect.txt`
4. Generate cleartext traffic to analyse: from Kali run `ftp TARGET` / `telnet TARGET` and log in with the lab's default test account.
5. Stop capture. In Wireshark use the filters listed in section 4 of the report; take screenshots.
6. Paste outputs/screenshots into the PDF's red [INSERT] slots, fill the findings table from YOUR results, then export the final PDF.
