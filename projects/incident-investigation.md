# Northgate — Digital Forensics and Incident Response

Author: Brandon Tran | Term 2 Security Foundations, Module 6 | November 2026

Authorized simulated incident investigation. Original worksheet and embedded screenshots document SIEM analysis, Windows event review, packet analysis and deleted file recovery.

| Evidence | Finding |
|---|---|
| Authentication records | 47 failed attempts followed by successful service-account logon (4624) |
| Share activity | HR and IT share access |
| Recovered batch artifact | Suspicious payroll collection behavior |
| Windows audit records | Security log cleared (1102), followed by logoff |
| Wireshark | Credentials exposed in unencrypted HTTP traffic |

```mermaid
flowchart LR
 A[Failed logons] --> B[Successful logon]
 B --> C[Share access]
 C --> D[Suspicious batch activity]
 D --> E[Audit log cleared]
 E --> F[Logoff]
```

Sequence reconstructed from worksheet; packet evidence does not establish how the service-account password was obtained. Actual exfiltration and attacker attribution are not established. Recommend credential rotation, encrypted transport, least privilege, centralized logging and evidence preservation. Original forensic exports unavailable for independent replay. Source: Module6_Tran.docx. Credentials, identifiers and raw evidence withheld.

## Detailed evidence interpretation

The worksheet records successful logon at 00:16:02, share access between 00:19:40 and 00:21:08, suspicious batch execution at 00:22:36 and audit log clearing beginning at 00:24:51 on November 25. These timestamps are from the simulated incident, not a live investigation.

The HTTP capture demonstrates exposure of credentials in transit. The recovered deleted batch artifact supports an inference of payroll collection intent, but neither proves successful data transfer. Correlating these sources improves confidence in the sequence without establishing attacker attribution.

## Proposed response workflow

Preserve original evidence before changes, contain affected accounts, rotate exposed credentials, investigate share permissions, remove unauthorized artifacts after preservation, restore backup operations with restricted privileges and monitor for recurrence. Record actions and evidence custody. These are recommendations, not completed response actions.
