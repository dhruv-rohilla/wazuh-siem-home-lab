# Investigation 01 — Windows Failed Login Detection

## 1. Overview

| Field | Details |
|---|---|
| Investigation ID | SOC-001 |
| Date | 10 December 2026 |
| Endpoint | TUF_DHRUV |
| Wazuh Agent ID | 001 |
| SIEM | Wazuh 4.14.11 |
| Severity | Level 5 |
| Status | Completed |

## 2. Objective

Generate a controlled Windows authentication failure and verify whether Wazuh can collect the corresponding security event and generate an alert.

## 3. Test Procedure

1. Created a temporary local Windows account named `WazuhLabTest`.
2. Attempted an interactive login using an incorrect password.
3. Verified that Windows generated Security Event ID `4625`.
4. Searched for the event in Wazuh Threat Hunting.
5. Examined the event fields and corresponding Wazuh detection rule.

## 4. Detection Details

| Field | Observed Value |
|---|---|
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Rule Description | Logon Failure - Unknown user or bad password |
| Rule Level | 5 |
| Target Username | WazuhLabTest |
| Target Domain | TUF_DHRUV |
| Logon Type | 2 (Interactive) |
| Status | 0xc000006d |
| SubStatus | 0xc000006a |
| Source Address | ::1 (IPv6 loopback) |
| Caller Process | C:\Windows\System32\svchost.exe |
| Authentication Package | Negotiate |
| Logon Process | seclogo |

## 5. Event Analysis

Windows generated Security Event ID `4625` after the controlled authentication attempt failed.

The event contained the following authentication status codes:

- `0xc000006d`: Generic logon failure.
- `0xc000006a`: Incorrect password.

The Wazuh agent collected the event through the Windows EventChannel integration and forwarded it to the Wazuh manager.

Wazuh matched the event against rule `60122`, generating a Level 5 alert.

The event's Subject account was `dhruv`, while the Target account was `WazuhLabTest`. The target account is the account whose authentication failed.

## 6. Investigation Outcome

**Result: Successful**

Verified the complete detection pipeline:

- Windows generated the failed authentication event.
- Wazuh agent collected the event.
- Wazuh manager processed and indexed the event.
- Wazuh generated the corresponding authentication-failure alert.

## 7. Recommended SOC Analyst Actions

- Review whether the failed login was expected.
- Check for repeated authentication failures.
- Correlate activity with other authentication events.
- Investigate the source endpoint and account involved.
- Escalate unexplained or repeated failures according to incident-handling procedures.

## 8. Conclusion

Successfully demonstrated Windows failed-login monitoring and alert investigation using Wazuh SIEM in a controlled home lab environment.

**Exercise Classification:** Controlled lab simulation, not a real-world attack.

## 9. Evidence

### Wazuh Failed Login Alert

![Wazuh failed login alert details](../Screenshots/01-failed-login-details.webp)

### Windows Security Event ID 4625

![Windows failed login event](../Screenshots/01-failed-login-event-id.png)
