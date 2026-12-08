# SOC Incident Investigation Report

## 1. Executive Summary

This investigation was conducted to analyse a Wazuh security alert involving the Windows process `sdbinst.exe`.

The alert was generated under Wazuh Rule ID **92058**, prompting an investigation into the process execution, parent-child process relationships, executable legitimacy, and associated endpoint activity.

The investigation involved reviewing process lineage, examining available Windows security telemetry, and validating contextual information to determine whether the observed activity represented malicious behaviour or legitimate Windows system activity.

The objective was to establish the nature of the alert, identify potentially suspicious indicators, document supporting evidence, and provide an evidence-based security assessment.

# SOC Incident Investigation Report

## 2. Incident Overview

| Field | Details |
|---|---|
| Incident Name | Suspicious Windows Process Activity |
| Affected Endpoint | Windows 11 |
| Detection Platform | Wazuh SIEM |
| Detection Rule ID | 92058 |
| Primary Process | `sdbinst.exe` |
| Parent Process | `svchost.exe` |
| Associated Service | Program Compatibility Assistant Service (PcaSvc) |
| Investigation Type | Endpoint Process Investigation |
| Investigation Status | Completed – Documentation Phase |

### Investigation Objective

The purpose of this investigation was to determine whether the execution of `sdbinst.exe` represented legitimate Windows functionality or potentially suspicious process activity.

Particular attention was given to the process execution chain, executable legitimacy, associated telemetry, and the contextual information surrounding the Wazuh detection.

The investigation aimed to establish whether the alert indicated malicious behaviour, suspicious activity requiring further monitoring, or legitimate system operations.
