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