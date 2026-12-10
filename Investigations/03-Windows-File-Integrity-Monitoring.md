# SOC Investigation 03 — Windows File Integrity Monitoring (FIM)

## 1. Overview

| Field | Details |
|---|---|
| Project | Wazuh SIEM Home Lab |
| Investigation | Windows File Integrity Monitoring |
| Endpoint | Windows 11 |
| Agent Name | `tuf_dhruv` |
| Agent ID | `001` |
| Monitored Directory | `C:\WazuhFIMLab` |
| Monitoring Mode | Realtime |
| Wazuh Version | 4.14.11 |
| Investigation Type | Controlled Lab Simulation |

## 2. Objective

The objective of this investigation was to configure Wazuh File Integrity Monitoring (FIM) on a Windows endpoint and verify its ability to detect file metadata changes, content modifications, and file deletion.

## 3. Configuration

The Wazuh Windows agent configuration file (`ossec.conf`) was updated to monitor the dedicated test directory.

Configuration added inside the `<syscheck>` section:

```xml
<directories check_all="yes" realtime="yes">C:\WazuhFIMLab</directories>
```

The Wazuh agent service was restarted after saving the configuration.

## 4. Test Procedure

The following controlled tests were performed:

1. Created `test-file.txt` inside `C:\WazuhFIMLab`.
2. Observed the resulting FIM alert in Wazuh.
3. Appended additional text to the file to test content modification detection.
4. Deleted the test file to verify deletion monitoring.

## 5. Detection Details

### Test 1 — Initial File Activity

| Field | Observed Value |
|---|---|
| File | `C:\WazuhFIMLab\test-file.txt` |
| Rule ID | 550 |
| Description | Integrity checksum changed. |
| Severity | Level 7 |
| Event | `modified` |
| Monitoring Mode | `realtime` |
| Changed Attributes | `mtime` |

Wazuh reported a modification-time change. The event was classified as `modified`, rather than `added`.

### Test 2 — File Content Modification

Additional text was appended to the existing file.

| Field | Observed Value |
|---|---|
| Rule ID | 550 |
| Description | Integrity checksum changed. |
| Severity | Level 7 |
| Event | `modified` |
| Monitoring Mode | `realtime` |
| Changed Attributes | `size, mtime, md5, sha1, sha256` |
| Previous Size | 44 bytes |
| New Size | 98 bytes |

The file hashes changed after modification.

**SHA-256 comparison:**

- Before: `7963a1360b5ef20e285f56653ff69a679f74e43deb88f5320b04668e379742f4`
- After: `f574fddb14e6ee1c44719fec95a494a894df5822a23c5904de30e7928133c0be`

This confirmed that Wazuh detected changes to the file's contents.

### Test 3 — File Deletion

The test file was deleted using PowerShell.

| Field | Observed Value |
|---|---|
| Rule ID | 553 |
| Description | File deleted. |
| Severity | Level 7 |
| Event | `deleted` |
| Monitoring Mode | `realtime` |
| File | `C:\WazuhFIMLab\test-file.txt` |

Wazuh successfully generated a deletion alert.

## 6. MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1565.001 | Stored Data Manipulation |
| T1070.004 | File Deletion |
| T1485 | Data Destruction |

These mappings were included in the corresponding Wazuh alerts.

## 7. Investigation Findings

- Configured real-time file monitoring on a dedicated Windows directory.
- Verified detection of file modification-time changes.
- Confirmed content modification through changes in MD5, SHA-1, and SHA-256 hashes.
- Successfully detected file deletion.
- Observed Wazuh Rule 550 for file modifications and Rule 553 for file deletion.

## 8. Recommended SOC Actions

- Verify whether the file modification or deletion was authorized.
- Identify the user and process responsible for the change.
- Compare file hashes against known-good baselines where available.
- Investigate unexpected changes to critical system files.
- Escalate suspicious or unauthorized modifications for further investigation.

## 9. Evidence

### FIM Metadata Change

![Wazuh FIM metadata change alert](../Screenshots/03-fim-metadata-change.png)

### FIM Content Modification

![Wazuh FIM content modification alert](../Screenshots/03-fim-content-modification.png)

### FIM File Deletion

![Wazuh FIM file deletion alert](../Screenshots/03-fim-file-deletion.png)

## 10. Conclusion

The investigation successfully demonstrated Wazuh File Integrity Monitoring on a Windows 11 endpoint.

Wazuh generated real-time alerts for file metadata changes, content modifications, and file deletion. The investigation verified the use of file hashes to identify content changes and demonstrated how FIM can support endpoint monitoring and detection of potentially unauthorized file modifications.

All activities were performed in a controlled personal home lab environment.
