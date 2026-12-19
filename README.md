# Security Homelab

Hands-on cybersecurity labs I'm building while working toward my B.S. in Computer Science. Every lab runs on my own machines in an isolated virtual lab, with a write-up covering how the attack works **and** how to defend against it.

Background: Army Reserve OR Tech, veteran, and full-time cath lab tech. I'm especially interested in security for healthcare and medical imaging systems.

## Lab Environment

| Component | Details |
|---|---|
| Host | MacBook Pro (Apple M5 Pro, 24 GB RAM) |
| Hypervisor | [UTM](https://mac.getutm.app) (QEMU, ARM64 virtualization) |
| Attack / work VM | Ubuntu 26.04 LTS (ARM64) |
| Targets | Additional VMs and Docker containers, all on a private virtual network |

```
  MacBook Pro (host)
  └── UTM
      ├── Ubuntu VM  ── tools: nmap, Wireshark, Burp Suite, Docker
      │    └── Docker targets (Juice Shop, Orthanc, ...)
      └── Target VM(s) on a private virtual network
```

## Labs

| # | Lab | Focus | Status |
|---|---|---|---|
| 01 | [Linux Hardening](01-linux-hardening/) | Firewall, SSH keys, updates, fail2ban, kernel settings (Lynis 63 → 78) | Complete |
| 02 | [Network Recon](02-network-recon/) | nmap scanning, attack surface, remediation | Planned |
| 03 | [Web App Attacks](03-web-app-attacks/) | OWASP Juice Shop, OWASP Top 10 | Planned |
| 04 | [Traffic Analysis](04-traffic-analysis/) | Wireshark, spotting attacks on the wire | Planned |
| 05 | [Log Monitoring](05-log-monitoring/) | Wazuh SIEM, detection and alerting | Planned |
| 06 | [Healthcare Imaging Security](06-healthcare-dicom/) | DICOM / Orthanc hardening | Planned |

## Write-up Format

Each lab follows the same structure (see [TEMPLATE.md](TEMPLATE.md)):

1. **Goal** - what I'm testing and why
2. **Setup** - VMs, tools, network diagram
3. **Steps** - commands and screenshots
4. **Findings** - what I discovered
5. **Fix** - how to defend against it
6. **What I Learned**

## Ethics

All testing in this repo is done only on systems I own, inside an isolated lab, or on platforms that give permission (TryHackMe, OverTheWire, picoCTF). Nothing here should be used against systems you don't have authorization to test.
