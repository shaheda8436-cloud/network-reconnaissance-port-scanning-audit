# Network Reconnaissance & Port Scanning Audit Report

## 1. Executive summary

**Assessment status:** Not yet performed  
**Target:** `192.168.56.20` (proposed; verify ownership and authorization)  
**Environment:** Private host-only training VM (verify)  
**Tools:** Nmap, Wireshark  
**Assessment date:** `[Enter date after assessment]`  
**Authorized by:** `[Owner / authorization reference]`

This report template is prepared for a controlled educational lab. It contains no actual scan results. Complete it only with observations collected from the authorized lab.

## 2. Scope and authorization

- In-scope asset: `[Verified asset and IP]`
- Owner: `[Name / organization]`
- Written authorization reference: `[Reference]`
- Approved test window: `[Start/end, IST]`
- Out-of-scope systems: All other hosts, public IPs, third-party systems, and unrelated networks.
- Excluded activities: DoS/stress testing, exploitation, persistence, credential collection, and third-party scanning.

## 3. Methodology

Describe the limited Nmap checks performed and the Wireshark capture interface, traffic generated, and display filters used. Include tool versions and relevant limitations.

## 4. Nmap results

| Port | Protocol | State | Service | Version / evidence | Notes |
|---|---|---|---|---|---|
| `[Observed]` | `[TCP/UDP]` | `[open/closed/filtered/open|filtered]` | `[Observed]` | `[Evidence file]` | `[Interpretation]` |

Do not fill this table with guessed or example results. An open port is not automatically a vulnerability.

### Nmap evidence

- Output filename: `[evidence/nmap/...]`
- Screenshot filename: `[if applicable]`
- Scan type and selected ports: `[Complete]`

## 5. Wireshark observations

| Observation | Protocol | Evidence filename | Security interpretation |
|---|---|---|---|
| `[Observed packet behaviour]` | `[HTTP/TLS/DNS/etc.]` | `[Screenshot filename]` | `[Explain carefully]` |

Record only traffic from your own lab. Never include real credentials, tokens, cookies, or other people's data.

## 6. Findings and risk assessment

| Finding ID | Observation | Impact | Likelihood | Severity | Recommendation |
|---|---|---|---|---|---|
| F-01 | `[Evidence-based observation]` | `[Low/Medium/High]` | `[Low/Medium/High]` | `[Rating]` | `[Mitigation]` |

Explain the basis for each rating. Distinguish confirmed vulnerabilities from informational observations.

## 7. Limitations

Document the target configuration, selected ports, scan limitations, packet-capture interface, encrypted traffic visibility limits, and any tests not performed.

## 8. Recommendations

List practical mitigations tied to the findings. Prioritize high-impact, evidence-supported issues.

## 9. Evidence index

| Evidence ID | Filename | Description | Sanitized for publication? |
|---|---|---|---|
| E-01 | `[filename]` | `[description]` | `[Yes/No]` |

## 10. Conclusion

`[Summarize only what the evidence supports.]`

**Report prepared by:** `[Name]`  
**Review status:** `[Draft / Reviewed]`
