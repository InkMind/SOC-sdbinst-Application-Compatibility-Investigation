# SOC Investigation: Windows Application Compatibility Alert (`sdbinst.exe`)

## 1. Project Overview

This investigation examines a **Wazuh Level 12 security alert** involving `sdbinst.exe`, the Windows Application Compatibility Database Installer.

The alert was associated with MITRE ATT&CK technique **T1546.011 – Application Shimming**, under the Persistence and Privilege Escalation tactics.

The objective was to determine whether the observed execution represented suspicious activity or legitimate Windows Program Compatibility Assistant (PCA) behavior.

## 2. Investigation Environment

- **SIEM:** Wazuh
- **Endpoint:** Windows 11 Pro
- **Endpoint Monitoring:** Wazuh Agent
- **Process Monitoring:** Sysmon
- **Log Analysis:** Windows Event Viewer
- **Threat Intelligence:** VirusTotal
- **Investigation Period:** December 7–8, 2026

## 3. Alert Details

| Field | Details |
|---|---|
| Detection Rule | 92058 |
| Alert Level | 12 |
| Description | Application Compatibility Database launched |
| Process | `sdbinst.exe` |
| Executable Path | `C:\Windows\System32\sdbinst.exe` |
| Command Line | `sdbinst.exe -m -bg` |
| User Context | `NT AUTHORITY\SYSTEM` |
| Parent Process | `svchost.exe` |
| Parent Service | Program Compatibility Assistant (`PcaSvc`) |
| MITRE ATT&CK | T1546.011 |

## 4. Investigation Activities

The following checks were performed:

1. Reviewed the original Wazuh alert and its MITRE ATT&CK mapping.
2. Examined Sysmon process creation events (Event ID 1).
3. Verified the executable's Authenticode digital signature.
4. Reviewed the executable's SHA256 hash using VirusTotal.
5. Inspected the Program Compatibility Assistant service configuration.
6. Analyzed repeated `sdbinst.exe` executions and their process relationships.
7. Examined the `PcaPatchDbTask` scheduled task.
8. Reviewed available Program Compatibility Assistant event logs.
9. Investigated the parent process lineage.
10. Compared original Sysmon file metadata with the current file metadata.

## 5. Key Findings

- The executable was located in the legitimate Windows System32 directory.
- Its Authenticode signature was valid and identified Microsoft Windows as the signer.
- VirusTotal reported no detections among the engines that completed analysis.
- The executable was launched under the SYSTEM account.
- Its parent process was associated with the Windows Program Compatibility Assistant service.
- On December 7, 2026, sixteen executions with the same observed command line and parent-process pattern were identified during the reviewed 24-hour period. A subsequent review of December 8, 2026, identified eight additional executions, documented in the incident investigation report.
- The process lineage was established as:

`services.exe → svchost.exe (PcaSvc) → sdbinst.exe → conhost.exe`

- The `PcaPatchDbTask` scheduled task was also examined, but a direct causal relationship with the observed `sdbinst.exe` executions was not established.

## 6. Outstanding Observations

The investigation identified several limitations that remain unresolved:

- The original Sysmon event reported file version `10.0.26100.9818`, while the current file metadata reported `10.0.26100.9549`.
- Both observations contained the same SHA256 hash.
- The exact trigger for the repeated executions was not established.
- The Task Scheduler Operational event channel was disabled, limiting historical task execution visibility.
- The observed scheduled task executions did not establish a direct causal relationship with `sdbinst.exe`.

These observations were documented rather than treated as proof of malicious activity.

## 7. MITRE ATT&CK Mapping

| Technique | Name | Relevance |
|---|---|---|
| T1546.011 | Application Shimming | The detection rule identifies activity associated with application compatibility database execution. |

The technique mapping indicates why the activity deserves investigation. It does not independently establish that malicious application shimming occurred.

## 8. Final Assessment

**Final Classification: Inconclusive – Further Validation Required.**

The investigation identified repeated `sdbinst.exe` executions associated with the Windows Program Compatibility Assistant service.

The executable's Microsoft Authenticode signature was valid, and Windows integrity checks reported no integrity violations for the inspected executable and service components.

However, the exact trigger for the observed executions and the purpose and origin of the registered custom application compatibility database remain unresolved.

The investigation did not establish confirmed malicious activity or a confirmed endpoint compromise.

The available evidence is insufficient to classify the activity as definitively benign. Further validation is therefore required.

## 9. Recommended Actions

- Preserve the original Wazuh alert and supporting evidence.
- Continue monitoring `sdbinst.exe` executions.
- Investigate changes in executable path, hash, command line, parent process, or execution context.
- Review any suspicious application compatibility database installations.
- Revisit the file-version discrepancy if additional historical evidence becomes available.
- Avoid disabling the Program Compatibility Assistant service or deleting the executable based solely on this alert.

## 10. Evidence and Documentation

The repository contains the supporting evidence and final investigation documentation.

### Investigation Report

- [View the Markdown Incident Investigation Report](SOC-Incident-Investigation-Report.md)
- [View the PDF Incident Investigation Report](sdbinst-Incident-Investigation-Report.pdf)

### Supporting Evidence

- [View Investigation Evidence Screenshots](evidence/evidence/)

The evidence directory contains 24 numbered screenshots documenting the Wazuh alert, executable verification, Sysmon process activity, Windows service analysis, scheduled task investigation, and process lineage.
## 11. Skills Demonstrated

- SIEM alert triage using Wazuh
- Windows endpoint investigation
- Sysmon Event ID 1 analysis
- Process lineage investigation
- Digital signature verification
- SHA256 hash analysis
- VirusTotal threat intelligence review
- Windows service and scheduled task investigation
- MITRE ATT&CK mapping
- Incident documentation and reporting

---

**Investigation conducted as part of my hands-on SOC Analyst training and cybersecurity portfolio.**
