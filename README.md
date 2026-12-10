# Wazuh SIEM Home Lab — Windows Security Monitoring & SOC Investigations

A hands-on cybersecurity project focused on deploying Wazuh SIEM, monitoring a Windows endpoint, detecting security events, and performing basic SOC investigations.

## Project Overview

This lab uses Wazuh to collect and analyze Windows security events through a centralized SIEM environment. It demonstrates endpoint onboarding, authentication monitoring, rule-based alert detection, and investigation of security events.

## Lab Architecture

- **SIEM:** Wazuh 4.14.11
- **Deployment:** Docker and Docker Compose
- **Host environment:** Ubuntu 24.04 on WSL2
- **Monitored endpoint:** Windows 11
- **Endpoint agent:** Wazuh Agent 4.14.11

## Implemented Features

- Deployed a single-node Wazuh environment.
- Enrolled and monitored a Windows 11 endpoint.
- Collected Windows Security Event Logs.
- Validated successful and failed authentication monitoring.
- Investigated Wazuh alerts and analyzed Windows authentication event fields.

## SOC Investigations

| # | Investigation | Windows Event ID | Wazuh Rule ID | Severity |
|---|---|---|---|---|
| 01 | [Windows Failed Login](Investigations/01-Windows-Failed-Login.md) | 4625 | 60122 | Level 5 |
| 02 | [Windows Successful Login](Investigations/02-Windows-Successful-Login.md) | 4624 | 60118 | Level 3 |
| 03 | [Windows File Integrity Monitoring](Investigations/03-Windows-File-Integrity-Monitoring.md) | File Monitoring | 550, 553 | Level 7 |
| 04 | [Windows Account Monitoring](Investigations/04-Windows-Account-Monitoring.md) | Detected account creation (4720), modification (4738), and deletion (4726) |
| 05 | Windows PowerShell Activity Monitoring | Event ID 4104 | PowerShell Script Block Logging |

Each investigation includes the test procedure, detection details, event analysis, findings, and supporting screenshots.
## Screenshots

### Failed Login Detection

![Wazuh failed login alert](Screenshots/01-failed-login-details.webp)

### Successful Login Detection

![Wazuh successful login alert](Screenshots/02-successful-login-wazuh-alert.png)

### File Integrity Monitoring

![FIM file deletion](Screenshots/03-fim-file-deletion.png)

### Windows Account Monitoring

![Account Modification Detection](Screenshots/04-account-modification.png)

![Account Creation Alert](Screenshots/04-account-creation-alert.png)

![Account Deletion Alert](Screenshots/04-account-deletion.png)

### Windows PowerShell Activity Monitoring

![PowerShell Alert](Screenshots/05-powershell-alert.png)

![PowerShell Event Details](Screenshots/05-powershell-event-details.png)

## Technologies Used

Wazuh, Docker, Docker Compose, Ubuntu, WSL2, Windows 11, Windows Event Logs, SIEM, SOC Monitoring.

## Project Status

**Ongoing** — Additional detection and investigation exercises are being developed.

---

*This is a personal home lab. Authentication events were generated through controlled testing in a local environment.*
