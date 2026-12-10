# Investigation 04 – Windows Account Monitoring

## Objective
Monitor Windows local account creation, modification, and deletion using Windows Security Events and Wazuh SIEM.

## Environment
- Operating System: Windows 11
- SIEM: Wazuh 4.14.11
- Agent: `tuf_dhruv` (Agent ID: `001`)
- Log Source: Windows Security EventChannel
- Audit Policy: User Account Management – Success enabled

## 1. Account Modification
- Windows Event ID: `4738`
- Test Account: `WazuhLabTest`
- Action: Modified the account description.
- Wazuh Rule ID: `60110`
- Alert Level: `8`
- Result: Wazuh detected the account modification.

![Account modification alert](../Screenshots/04-account-modification.png)

## 2. Account Creation
- Windows Event ID: `4720`
- Test Account: `WazuhCreateTest`
- Action: Created a temporary local Windows account.
- Wazuh Rule ID: `60109`
- Alert Level: `8`
- MITRE ATT&CK: `T1098` – Account Manipulation
- Result: Wazuh detected the account creation.

![Account creation alert](../Screenshots/04-account-creation.png)

![Account creation event details](../Screenshots/04-account-creation-details.png)

## 3. Account Deletion
- Windows Event ID: `4726`
- Test Account: `WazuhCreateTest`
- Action: Deleted the temporary local Windows account.
- Wazuh Rule ID: `60111`
- Alert Level: `8`
- MITRE ATT&CK:
  - `T1098` – Account Manipulation
  - `T1531` – Account Access Removal
- Result: Wazuh detected the account deletion.

![Account deletion alert](../Screenshots/04-account-deletion.png)

![Account deletion event details](../Screenshots/04-account-deletion-details.png)

## Findings
- Windows Security auditing successfully recorded account creation, modification, and deletion.
- Wazuh collected the corresponding Security events from the Windows endpoint.
- Alerts identified the affected account and the user performing the action.
- Wazuh assigned detection rules and severity levels to all three events.

## Conclusion
Successfully configured and validated Windows account activity monitoring using Wazuh. The investigation demonstrated detection of local account creation, modification, and deletion through Windows Security Event IDs `4720`, `4738`, and `4726`.
