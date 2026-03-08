# Setting Up a Purple Team Detection Lab

This documents my actual setup process — including the parts that didn't work the first time.

## What I Built

A detection pipeline: Windows endpoint → Sysmon → Splunk Forwarder → Splunk SIEM.

The goal is simple: run attacks on the Windows box, see if Splunk catches them.

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Attacker   │ ───► │  Windows    │ ───► │   Splunk    │
│  (Kali)     │      │  + Sysmon   │      │   (SIEM)    │
└─────────────┘      └─────────────┘      └─────────────┘
     Attack              Logs              Detection
```

## Environment

- **Hypervisor:** Proxmox
- **Target:** Windows 10 VM (already had it)
- **SIEM:** Splunk Enterprise (free tier, 500MB/day — enough for a lab)
- **Telemetry:** Sysmon with SwiftOnSecurity config

## Step 1: Sysmon Installation

Open an admin PowerShell on the Windows VM:

```powershell
# Create a working directory
New-Item -ItemType Directory -Path "C:\Tools" -Force
cd C:\Tools

# Download Sysmon
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive -Path "Sysmon.zip" -DestinationPath ".\Sysmon" -Force

# Grab the SwiftOnSecurity config
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "sysmon-config.xml"

# Install with the config
.\Sysmon\Sysmon64.exe -accepteula -i sysmon-config.xml
```

Verify it's running:

```powershell
Get-Service Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

If you see events, Sysmon is working.

## Step 2: Splunk Universal Forwarder

Download the forwarder from [Splunk's site](https://www.splunk.com/en_us/download/universal-forwarder.html). During installation, point it at your Splunk indexer (port 9997).

Create `inputs.conf` at `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = windows
sourcetype = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational

[WinEventLog://Security]
disabled = 0
index = windows
sourcetype = XmlWinEventLog:Security

[WinEventLog://System]
disabled = 0
index = windows
sourcetype = XmlWinEventLog:System
```

Restart the forwarder:

```powershell
Restart-Service SplunkForwarder
```

## Step 3: Splunk Server Setup

On Splunk:

1. Create a `windows` index (Settings → Indexes → New Index)
2. Install the "Splunk Add-on for Sysmon" from Splunkbase
3. Make sure port 9997 is open for receiving

Test that logs are arriving:

```spl
index=windows | head 10
```

## The Problem I Hit

Logs were there. I could see them in Splunk. But my searches returned nothing.

I kept searching for things like:

```spl
index=windows EventCode=10 TargetImage="*lsass.exe"
```

Empty. Every time.

### What Went Wrong

The logs were in XML format (`XmlWinEventLog`). The fields I was searching for existed, but they were nested inside the XML structure, not extracted as top-level fields.

When I actually looked at a raw event (`| head 1`), I saw the XML structure. The data was there — I just wasn't querying it correctly.

### The Fix

Two options:

1. **Use the Sysmon TA properly** — It extracts fields from XML. Make sure props.conf and transforms.conf are set up, or just use the TA's built-in field extractions.

2. **Query the XML directly** — Use `spath` or XPath if the TA isn't parsing things:

```spl
index=windows sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search EventCode=10
```

I went with option 1: reinstalled the Sysmon TA, restarted Splunk, and the fields appeared.

### Lesson Learned

Before writing detection rules, look at one raw event. Understand what format your logs are in. I wasted an hour searching for fields that weren't extracted yet.

## Current State

- ✅ Sysmon collecting endpoint telemetry
- ✅ Forwarder shipping logs to Splunk
- ✅ Splunk indexing and parsing correctly
- ⏳ Attack simulations (Atomic Red Team) — next step
- ⏳ Detection rules — after I have attacks to detect

## What's Next

1. Set up Kali VM with Atomic Red Team
2. Run Mimikatz (T1003.001) against the Windows box
3. Write a detection rule for LSASS access
4. Document the detection with MITRE ATT&CK mapping

## Resources

- [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) — The Sysmon config I used
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) — Attack simulation framework
- [Splunk Add-on for Sysmon](https://splunkbase.splunk.com/app/5709) — Parses Sysmon XML properly

---

*Last updated: March 2026*
