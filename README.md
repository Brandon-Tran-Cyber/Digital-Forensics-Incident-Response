# Digital Forensics & Incident Response

**Brandon Tran | Cybersecurity student, RRC Polytech**

Evidence correlation, Windows audit events, packet analysis and forensic recovery.

## Project index

| Project | Academic scope |
|---|---|
| [Northgate incident investigation](projects/incident-investigation.md) | Term 2 — Security Foundations |

## Evidence and professional standards

Projects distinguish observed lab results from proposed controls, estimates and future validation. Collaborative coursework is identified where documented. Original credentials, personal network information, raw logs and unredacted screenshots are not published. These are educational projects, not claims of production experience.

[Main cybersecurity portfolio](https://github.com/Brandon-Tran-Cyber/Cybersecurity-homelab)

## Investigation methodology

The Northgate Module 6 worksheet combines SIEM records, a packet capture and a disk image. The investigation reconstructs a sequence by comparing independent evidence sources rather than assuming every suspicious event proves compromise.

| Sequence | Evidence and interpretation |
|---|---|
| Initial exposure | HTTP capture contained plaintext credentials; acquisition of the service-account password is not established |
| Authentication | 47 failed logons followed by a successful service-account logon |
| Resource access | IT and HR share access recorded |
| Execution | Suspicious batch activity; recovered deleted artifact indicates payroll collection intent |
| Anti-forensics | Security log clearing followed by logoff |

## Response recommendations

Contain affected identities and preserve evidence; rotate compromised credentials; enforce HTTPS and appropriate MFA; restrict service-account privileges and share access; configure monitored lockout policies; protect centralized logs. Recovery should validate backup operations and monitor for recurrence. These are proposed response actions, not actions performed on a real organization.

## Evidence limitations

The worksheet and screenshots support the reconstructed sequence, but original forensic exports are unavailable for independent replay. Exfiltration, attacker identity and the exact service-account credential acquisition mechanism are not established. Public documentation omits credentials, original addresses and raw captures.
