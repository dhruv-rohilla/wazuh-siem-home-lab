# Investigation 02 — Windows Successful Login Detection

## 1. Overview

| Field | Details |
|---|---|
| Investigation ID | SOC-002 |
| Date | 10 December 2026 |
| Endpoint | TUF_DHRUV |
| Wazuh Agent ID | 001 |
| SIEM | Wazuh 4.14.11 |
| Severity | Level 3 |
| Status | Completed |

## 2. Objective

Validate successful Windows authentication monitoring and verify that Wazuh collects and classifies successful login events.

## 3. Test Procedure

1. Reset the password of the temporary local account `WazuhLabTest`.
2. Used Windows `runas` to launch Command Prompt under the test account.
3. Verified successful authentication through Windows Security Event ID `4624`.
4. Searched for the event in Wazuh Threat Hunting.
5. Examined the event fields and corresponding Wazuh detection rule.

## 4. Detection Details

| Field | Observed Value |
|---|---|
| Windows Event ID | 4624 |
| Wazuh Rule ID | 60118 |
| Rule Description | Windows Workstation Logon Success |
| Rule Level | 3 |
| Target Username | WazuhLabTest |
| Target Domain | tuf_dhruv |
| Logon Type | 2 (Interactive) |
| Source Address | ::1 (IPv6 loopback) |
| Process Name | C:\Windows\System32\svchost.exe |
| Authentication Package | Negotiate |
| Logon Process | seclogo |
| MITRE ATT&CK | T1078 — Valid Accounts |

## 5. Event Analysis

Windows generated Security Event ID `4624` after the test account successfully authenticated.

The Wazuh agent collected the event through the Windows EventChannel integration and forwarded it to the Wazuh manager.

Wazuh matched the event against rule `60118`, generating a Level 3 alert classified under `authentication_success`.

The event was mapped to MITRE ATT&CK technique T1078 (Valid Accounts).

## 6. Investigation Outcome

**Result: Successful**

Verified that:

- Windows generated a successful authentication event.
- Wazuh collected and indexed the event.
- Wazuh matched the event against rule `60118`.
- The successful login was visible in the Wazuh dashboard.

## 7. SOC Analyst Relevance

Successful authentication events can provide useful context during investigations.

Analysts can correlate successful logins with preceding failed attempts, account activity, endpoint information, and other security events to identify potentially suspicious authentication patterns.

A successful login alone does not establish malicious activity.

## 8. Conclusion

Successfully validated successful Windows authentication monitoring and Wazuh alert generation in a controlled home lab environment.

**Exercise Classification:** Controlled lab simulation, not a real-world attack.

## 9. Evidence

### Wazuh Successful Login Alert

![Wazuh successful login alert](../Screenshots/02-successful-login-wazuh-alert.png)

### Windows Security Event ID 4624

![Windows successful login event](../Screenshots/02-successful-login-event-4624.png)
