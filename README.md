# EDR Detection Lab

A hands-on lab for endpoint detection using Sysmon, Splunk, and attack simulation.

## What This Is

A detection pipeline I built to learn how endpoint telemetry works in practice:

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Attacker   │ ───► │  Windows    │ ───► │   Splunk    │
│  (Kali)     │      │  + Sysmon   │      │   (SIEM)    │
└─────────────┘      └─────────────┘      └─────────────┘
     Attack              Logs              Detection
```

Run attacks. See what logs they generate. Write rules to catch them.

## Stack

| Component | Purpose |
|-----------|---------|
| Windows 10 VM | Target endpoint |
| [Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon) | Endpoint telemetry |
| [Splunk](https://www.splunk.com/) | Log aggregation + detection |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Attack simulation |

## Current Progress

- [x] Sysmon deployment with SwiftOnSecurity config
- [x] Splunk Universal Forwarder setup
- [x] Log ingestion and parsing
- [x] Attack simulations (Mimikatz, Kerberoasting)
- [x] Detection rules with MITRE ATT&CK mapping

## Quick Start

See [SETUP.md](SETUP.md) for full installation steps and troubleshooting.

## Planned Detections

| MITRE ID | Technique | Status |
|----------|-----------|--------|
| T1003.001 | LSASS Memory Dump | [Done](detections/T1003.001-lsass-dump/) |
| T1558.003 | Kerberoasting | Planned |
| T1021.001 | RDP Lateral Movement | Planned |

## Structure

```
edr-detection-lab/
├── README.md
├── SETUP.md           # Installation guide + lessons learned
└── detections/        # Detection rules with evidence
    └── T1003.001-lsass-dump/
```

## Why I Built This

I wanted to understand detection engineering from the ground up — not just run tools, but know why alerts fire and how to tune them. This lab is my sandbox for that.

## Resources

- [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [MITRE ATT&CK](https://attack.mitre.org/)

## Author

**Arda Fidancı**  
Cybersecurity student focused on Blue Team and SOC operations.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/arda-fidancı-50a0a9305/)
[![HackTheBox](https://img.shields.io/badge/HackTheBox-Profile-brightgreen?style=flat-square)](https://app.hackthebox.com/users/2467755)
