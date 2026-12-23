# Network Security Assessment

**Assessment date:** December 23, 2026  
**Target:** Metasploitable 2 (192.168.77.100)  
**Scope:** One intentionally vulnerable virtual machine on the CyberLab internal network  
**Assessment type:** Network and service discovery with initial advisory research

## Executive summary

The assessment established connectivity from Kali Linux to the training target and identified 23 open TCP ports out of the 1,000 examined by the default Nmap scan. Service probing returned multiple legacy or inherently insecure services. The findings below prioritize network exposure and outdated components rather than claiming successful exploitation.

## Results and risk assessment

Risk labels below are qualitative lab priorities. They are not a formal CVSS calculation, except where an official published CVSS score is explicitly identified.

| ID | Observation | Risk priority | Evidence and recommendation |
| --- | --- | --- | --- |
| F-01 | Service fingerprint suggests a privileged shell | Critical (potential) | Nmap identified TCP 1524 as a Metasploitable root shell. Verify the service through local administrative inspection; remove unauthorized shell listeners, restrict access, and investigate how they were configured. Remote access was not attempted. |
| F-02 | FTP version matches a historically compromised release | Critical (potential) | TCP 21 reported vsftpd 2.3.4. NVD documents CVE-2011-2523 in specific compromised distributions of that release (published CVSS 3.1: 9.8). A banner is insufficient to establish the installed binary's provenance. Verify locally against trusted packages, replace with a supported version, or disable FTP if unnecessary. |
| F-03 | Cleartext remote administration | High | TCP 23 reported Linux Telnet. TCP 512–514 also showed legacy remote-access services. Disable unnecessary legacy services and use supported, encrypted SSH with restricted access and strong authentication. |
| F-04 | Unsupported web server | High | TCP 80 reported Apache HTTP Server 2.2.8. The Apache project states that the 2.2 branch reached end of life in December 2017. Migrate to a supported branch and validate application compatibility. |
| F-05 | Broad database and remote-service exposure | Medium (context-dependent) | TCP 3306, 5432, 5900, and 8180 were reachable from the lab scanner. Assess business need and authentication, limit access to authorized clients, and maintain supported software. Port exposure alone does not prove a vulnerability. |

## Recommended remediation sequence

1. Keep the training target isolated; do not connect it to a bridged network or expose it publicly.
2. Inventory service owners and remove unnecessary listeners or suspicious privileged services.
3. Replace cleartext remote administration protocols with encrypted alternatives.
4. Upgrade unsupported and potentially compromised software from trusted sources.
5. Restrict access to services by network segment and authorized clients.
6. After remediation, repeat the same connectivity and service scans on an authorized test system to compare results.

No remediation was applied to this intentionally vulnerable VM; it is retained as a practice target.

## Validation plan

For a future controlled assessment, record installed package versions locally, verify advisory applicability, document before-and-after service visibility, and compare the new output against the baseline. Do not claim a vulnerability is confirmed solely because its version is shown by a scanner.

## References

- National Vulnerability Database, [CVE-2011-2523](https://nvd.nist.gov/vuln/detail/CVE-2011-2523) — the advisory specifies a compromised distribution time window for vsftpd 2.3.4.
- Apache HTTP Server Project, [Apache HTTP Server 2.2 vulnerabilities and end-of-life notice](https://httpd.apache.org/security/vulnerabilities_22.html).
- Nmap Reference Guide, [Service and version detection](https://nmap.org/book/man-version-detection.html).
- Nmap Reference Guide, [Target specification and reverse DNS option](https://nmap.org/book/man-target-specification.html).

## Assessment limitations

- Only the default 1,000 TCP ports were assessed; UDP and the remaining TCP ports were out of scope.
- Service fingerprints are observations, not verified package inventories, and may be inaccurate.
- No exploitation, credential testing, or post-remediation validation occurred.
- A screenshot-derived service inventory was prepared as evidence; the raw scanner output was not exported for this portfolio revision.
