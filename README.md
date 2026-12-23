# Cybersecurity Homelab — Network Security Assessment

A hands-on beginner cybersecurity project covering virtual lab isolation, host connectivity, TCP port discovery, service identification, and initial vulnerability research.

## Project objective

Build an isolated two-machine lab, map the target's exposed services, and translate scan results into actionable remediation recommendations. All testing is limited to an intentionally vulnerable virtual machine.

## Lab environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| Assessment machine | Kali Linux 2026.4 |
| Training target | Metasploitable 2 |
| Network | VirtualBox Internal Network, CyberLab |
| Lab subnet | 192.168.77.0/24 |
| Target IP | 192.168.77.100 |
| Scanner | Nmap 7.991 |

```mermaid
flowchart TB
    Host["Windows host • Oracle VirtualBox"]
    subgraph Lab["CyberLab • isolated internal network"]
        Kali["Kali Linux<br/>Assessment machine"]
        Target["Metasploitable 2<br/>192.168.77.100"]
        Kali <-->|"ICMP and TCP discovery"| Target
    end
    Host --- Lab
```

Both guests used the same VirtualBox internal network. The target had no bridged or NAT network connection during the assessment.

## Methodology

The following commands were executed in the lab:

| Step | Command | Purpose |
| --- | --- | --- |
| 1 | `ifconfig` (target) | Confirm target's private IP address |
| 2 | `ping -c 4 192.168.77.100` | Validate connectivity from Kali |
| 3 | `nmap -n 192.168.77.100` | Discover accessible TCP ports |
| 4 | `nmap -n -sV 192.168.77.100` | Identify running services and software versions |

The initial Nmap attempt encountered a DNS resolver assertion. Adding `-n` disabled reverse DNS lookups and allowed the scan to complete on the offline lab.

## Results

| Metric | Observed result |
| --- | --- |
| Reachability | 4 of 4 ICMP replies |
| Packet loss | 0% |
| Average round-trip time | 0.233 ms |
| TCP ports examined | 1,000 (Nmap default scan) |
| Open TCP ports | 23 |
| Closed TCP ports | 977 |
| Service-version scan duration | 11.62 seconds |

Notable observations included an FTP service reporting vsftpd 2.3.4, Telnet, an unsupported Apache 2.2.x web server, and a service fingerprint indicating a root shell. These are risk indicators; a version banner alone does not establish exploitability.

## Visual evidence

These are cropped screenshots of the actual lab session, not generated illustrations. Black rectangles redact the lab NIC's MAC-related identifiers and a local login prompt.

### Target network configuration

![Metasploitable terminal showing the target's isolated private IP address](evidence/screenshots/target-network-address.png)

### Nmap service-version scan

![Kali terminal showing the completed Nmap service-version scan and 23 open TCP ports](evidence/screenshots/nmap-service-scan.png)

## Deliverables

- [Assessment report](reports/network-assessment.md) — findings, evidence, and prioritized remediation.
- [Scan evidence](evidence/scan-summary.txt) — sanitized transcript reconstructed from observed terminal output.
- [Service inventory](evidence/services.csv) — the twenty-three observed open TCP ports.

The text evidence and cropped screenshots intentionally omit device MAC addresses, personal desktop information, and host account details. The target address belongs to the isolated training network.

## Skills practiced

- Virtual machine provisioning and internal-network configuration
- Basic Linux networking and troubleshooting
- Nmap port scanning and service-version discovery
- Vulnerability research using public advisories
- Risk-based remediation planning
- Technical documentation and evidence handling

## Scope and limitations

This is a guided, personal training project, not a professional penetration test. No exploitation or credential attacks were performed. Proposed remediations have not yet been implemented or retested. Setup troubleshooting and portfolio drafting were AI-assisted; the observed scans were run in the lab and the included evidence is a screenshot-based reconstruction rather than the original Nmap export.
