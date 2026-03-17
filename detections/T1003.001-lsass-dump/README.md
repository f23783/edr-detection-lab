# T1003.001 - LSASS Credential Dumping via comsvcs.dll

Attackers dump LSASS memory to steal credentials. This detection catches the comsvcs.dll method.

## The Attack

Windows has a built-in DLL (`comsvcs.dll`) that can create process dumps. Attackers abuse it:

```powershell
rundll32.exe C:\Windows\System32\comsvcs.dll, MiniDump <lsass_pid> output.dmp full
```

This bypasses most antivirus because:
- `rundll32.exe` is a legitimate Windows binary
- `comsvcs.dll` is signed by Microsoft
- No third-party tools needed

## Detection Logic

We look for `rundll32.exe` executing with `comsvcs.dll` and `MiniDump` in the command line. That combination has no legitimate use case.

**Sysmon EventID:** 1 (Process Creation)

See [detection.md](detection.md) for the Splunk query.

## Testing

Used Atomic Red Team test #2:

```powershell
Invoke-AtomicTest T1003.001 -TestNumbers 2
```

## Evidence

### Splunk Detection
![Splunk showing the detection](T1003.001%20-%20LSASS%20Credential%20Dumping%20(comsvcs.dll)%20-%20splunk.png)

### Test Execution
![Atomic Red Team test](T1003.001%20-%20LSASS%20Credential%20Dumping%20(comsvcs.dll)%20-%20powershell.png)

## What I Learned

The original plan was to detect this with Sysmon EventID 10 (ProcessAccess). Didn't work at first because the SwiftOnSecurity config had ProcessAccess rules empty. Had to add:

```xml
<ProcessAccess onmatch="include">
    <TargetImage condition="is">C:\Windows\system32\lsass.exe</TargetImage>
</ProcessAccess>
```

But EventID 1 turned out to be more reliable for this specific technique. The command line gives you everything you need.

## References

- [MITRE ATT&CK T1003.001](https://attack.mitre.org/techniques/T1003/001/)
- [Atomic Red Team T1003.001](https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1003.001/T1003.001.md)
