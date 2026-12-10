# Investigation 05 – Windows PowerShell Activity Monitoring

## Objective
Configure Wazuh to monitor Windows PowerShell activity and collect PowerShell Script Block Logging events for security monitoring and analysis.

## Configuration
- Enabled PowerShell Script Block Logging through the Windows Group Policy registry setting.
- Verified that `EnableScriptBlockLogging` was set to `1`.
- Configured the Wazuh Windows agent to collect events from `Microsoft-Windows-PowerShell/Operational`.
- Filtered the collected events for Windows Event ID `4104`.
- Restarted the Wazuh agent to apply the configuration.

## Detection Evidence

| Field | Value |
|---|---|
| Agent | `tuf_dhruv` |
| Windows Event ID | `4104` |
| Event Channel | `Microsoft-Windows-PowerShell/Operational` |
| Wazuh Rule ID | `91816` |
| Alert Level | `4` |
| MITRE ATT&CK ID | `T1082` |
| Technique | System Information Discovery |
| Tactic | Discovery |

## Observed Activity
Wazuh successfully collected a PowerShell Script Block Logging event containing a command that exported the local security policy using `secedit`, queried the `ResetLockoutCount` setting, and removed the temporary export file.

The event included the PowerShell script block text, script block ID, process information, and Windows event metadata.

## Result
Successfully configured PowerShell Script Block Logging and verified that Wazuh ingested and generated an alert for a PowerShell Operational event (Event ID 4104).

The detected activity was classified by Wazuh under System Information Discovery (T1082).

## Screenshots
- `05-powershell-alert.png` – Wazuh alert overview.
- `05-powershell-event-details.png` – Expanded Windows Event 4104 details.
