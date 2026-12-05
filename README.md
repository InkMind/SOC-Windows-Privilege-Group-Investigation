# Windows Privileged Group Membership Investigation

## Overview

This project documents a hands-on SOC investigation into local Windows security group membership changes, with a focus on modifications to the **Administrators** group.

The investigation used a controlled test account to simulate a privileged group membership change, generate Windows Security audit events, and evaluate how Wazuh detects and classifies these changes.

The objective was to understand how a SOC analyst can identify, investigate, correlate, and document potentially suspicious changes to local account privileges.

## Lab Environment

| Component | Configuration |
|---|---|
| Endpoint | Windows 11 Pro |
| SIEM | Wazuh 4.14.10 |
| Wazuh Agent | Windows-Laptop |
| Agent ID | 001 |
| Telemetry | Windows Security Event Logs |
| Monitoring | Wazuh Security Events |
| Test account | SOC-Lab-PrivTest |

## Investigation Objectives

- Establish a baseline of local Administrators group membership.
- Monitor local security group membership changes.
- Investigate Windows Security Event ID 4732 (member added to a security-enabled local group).
- Investigate Windows Security Event ID 4733 (member removed from a security-enabled local group).
- Compare Wazuh detection of Users and Administrators group modifications.
- Correlate Windows audit events with Wazuh alerts.
- Restore the original endpoint configuration after testing.

## Investigation Methodology

### 1. Baseline Assessment

The initial local Administrators group membership was recorded.

The original members were:
- `Administrator`
- `hp`

### 2. Controlled Group Membership Changes

A temporary local account, `SOC-Lab-PrivTest`, was created for the investigation.

The account was initially added to the local Users group and subsequently added to the local Administrators group.

This provided a controlled way to generate and compare group membership modification events.

### 3. Windows Security Event Analysis

The investigation examined the following Windows Security events:

| Event ID | Description |
|---|---|
| 4732 | A member was added to a security-enabled local group. |
| 4733 | A member was removed from a security-enabled local group. |

The events were examined for the initiating account, affected member SID, target group, timestamp, and Logon ID.

### 4. Wazuh Detection and Analysis

Wazuh successfully received the relevant Windows Security events and generated alerts.

**Users group modification**

| Field | Result |
|---|---|
| Rule ID | 60170 |
| Rule description | Users Group Changed |
| Severity level | 5 |

**Administrators group modification**

| Field | Result |
|---|---|
| Rule ID | 60154 |
| Rule description | Administrators Group Changed |
| Severity level | 12 |

The Administrators group addition and removal both triggered Rule 60154 at Level 12.

The removal event was correlated across Windows and Wazuh:

- Windows event timestamp: December 5, 2026, 00:16:36
- Wazuh alert timestamp: December 5, 2026, 00:16:38
- Windows Event ID: 4733
- Windows Record ID: 1447206

This demonstrated successful event collection and alert generation, with approximately two seconds between the Windows event and Wazuh alert timestamps.

## Key Findings

1. Windows generated Event ID 4732 when the temporary account was added to local security groups.
2. Windows generated Event ID 4733 when the temporary account was removed from the Administrators group.
3. Wazuh detected the Users group modification using Rule 60170, Level 5.
4. Wazuh detected the Administrators group addition and removal using Rule 60154, Level 12.
5. The Wazuh removal alert closely correlated with the corresponding Windows Security event.
6. The configured Wazuh rules assigned different severity levels to Users and Administrators group changes.

**MITRE ATT&CK metadata note:** Wazuh displayed T1484 metadata for these alerts. This metadata was recorded as rule information, not treated as proof of domain policy modification. The observed activity involved local Windows security group membership changes.

## Evidence Collection

The following screenshots document the investigation:

| Evidence | Description |
## Evidence Collection

The following screenshots provide supporting evidence for the investigation.

### Users Group Modification

1. [Wazuh Users Group Alert Overview](01-wazuh-users-group-change-overview.png)
2. [Wazuh Users Group Alert Fields](02-wazuh-users-group-change-fields.png)
3. [Full Windows Event Message](03-wazuh-users-group-change-full-message.png)

### Administrators Group Addition

4. [Windows Administrators Group Membership](04-windows-administrators-group-membership.png)
5. [Windows Security Event ID 4732](05-windows-event-4732-admin-addition.png)
6. [Wazuh Administrators Alert Overview](06-wazuh-admin-group-change-overview.png)
7. [Wazuh Administrators Alert Fields](07-wazuh-admin-group-change-fields.png)
8. [Full Windows Event Message](08-wazuh-admin-group-change-full-message.png)

### Administrators Group Removal

9. [Windows Security Event ID 4733](09-windows-event-4733-admin-removal.png)
10. [Wazuh Removal Alert Overview](10-wazuh-admin-group-removal-overview.png)
11. [Wazuh Removal Alert Fields](11-wazuh-admin-group-removal-fields.png)
## Cleanup and Verification

After evidence collection:

- The temporary account was removed from the Administrators group.
- Its remaining Users group membership was removed.
- Its absence from all checked local groups was verified.
- The temporary account was deleted.
- The original Administrators group membership was verified as restored.

The final Administrators group contained only the original members:

- `Administrator`
- `hp`

## Investigation Conclusion

This controlled investigation demonstrated how Windows Security auditing and Wazuh can be used to monitor local security group membership changes.

It provided practical experience in identifying privileged group modifications, correlating endpoint events with SIEM alerts, evaluating detection severity, preserving investigation evidence, and restoring the test environment.

**Final classification:** Benign — Authorized Controlled Lab Activity.

No unauthorized privilege escalation or exploitation was established during this exercise.

## Skills Practiced

- Windows Security Event Log Analysis
- Wazuh SIEM Monitoring
- Local Account and Group Administration
- Privileged Group Change Detection
- Event Correlation
- Security Alert Triage
- Evidence Collection and Documentation
- MITRE ATT&CK Metadata Interpretation
