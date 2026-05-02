# Lab 15: Digital Forensics Investigation

A complete digital forensics investigation report documenting a ransomware incident using industry-standard methodology (NIST SP 800-86), chain of custody procedures, Autopsy and Volatility 3 analysis, MITRE ATT&CK technique mapping, and IOC documentation. Delivered as a professional dark-themed HTML report.

## Problem This Solves

Digital forensics methodology is required for IR Analyst roles and tested in security interviews. Having a documented investigation shows examiner methodology, attention to detail, and the ability to tell a complete attack story from artifacts. This lab covers the full forensic process: evidence collection, disk and memory analysis, timeline reconstruction, and the final report delivered in a format you can show a hiring manager.

## Features

- Complete forensic investigation of a LockBit 3.0 ransomware + data exfiltration incident (CASE-2026-0042)
- Chain of custody table with SHA-256 verification for 7 evidence items (4 disk, 2 memory, 1 PCAP)
- NIST SP 800-86 four-phase methodology: Collection, Examination, Analysis, Reporting
- Detailed incident timeline with 10 timestamped events from initial phishing to ransomware execution
- 12 findings (3 Critical, 6 High, 3 Medium) including memory forensics artifacts from Volatility 3
- MITRE ATT&CK mapping for 13 techniques across the full kill chain
- 8 IOCs with type, confidence, and description
- Appendix of Autopsy, Volatility 3, Eric Zimmerman Tools, and YARA commands used
- Self-contained HTML file -- no dependencies required

## Screenshot of Actual Output

![Forensic Investigation Report](screenshots/1.png)

## Usage

```bash
open forensic_investigation.html
```

No installation required. Open in any browser.

## Forensic Tools Referenced

| Tool | Purpose |
|---|---|
| Autopsy 4.21 | Disk forensics, file recovery, timeline analysis |
| Volatility 3 | Memory forensics -- process analysis, credential extraction |
| FTK Imager | Write-blocked imaging, SHA-256 hash verification |
| Wireshark | PCAP analysis, C2 traffic identification |
| Eric Zimmerman Tools | $MFT, prefetch, registry, event log parsing |
| YARA | LockBit 3.0 signature matching |

## MITRE ATT&CK Techniques Covered

T1566.001 Spearphishing | T1204.002 Malicious File | T1055.001 Process Injection | T1003.001 LSASS Dump | T1550.002 Pass-the-Hash | T1021.002 PsExec | T1048 Exfiltration | T1486 Data Encrypted | T1490 Inhibit Recovery | T1489 Service Stop
