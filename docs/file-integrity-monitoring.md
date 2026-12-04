
# File Integrity Monitoring

## Overview

Configured real-time File Integrity Monitoring (FIM) on the Windows and Linux endpoints using the Wazuh Syscheck module. Monitored designated directories to detect file creation, modification, and deletion events.

## FIM Configuration

| Endpoint | Monitored Directory | Monitoring Mode |
|---|---|---|
| Windows 11 Pro | `C:\CompanyData` | Real-time |
| Ubuntu Server 24.04.5 LTS | `/opt/company-data` | Real-time |

## 1. Windows File Integrity Monitoring

Configured the Wazuh Agent on the Windows endpoint to monitor `C:\CompanyData`.

Added the following configuration inside the `<syscheck>` section of the agent's `ossec.conf` file:

```xml
<directories realtime="yes">C:\CompanyData</directories>
```

- Created the monitored directory.
- Enabled real-time monitoring.
- Restarted the Wazuh Agent service to apply the configuration.
- Created a test file named `payroll.txt`.
- Modified and deleted the test file.
- Verified the resulting FIM events in the Wazuh Dashboard.

## 2. Linux File Integrity Monitoring

Configured the Wazuh Agent on the Linux endpoint to monitor `/opt/company-data`.

Added the following configuration inside the `<syscheck>` section of `/var/ossec/etc/ossec.conf`:

```xml
<directories realtime="yes">/opt/company-data</directories>
```

- Created the monitored directory.
- Enabled real-time monitoring.
- Restarted the Wazuh Agent service to apply the configuration.
- Created test files named `test.txt` and `newfile.txt`.
- Modified and deleted test files.
- Verified the resulting FIM events in the Wazuh Dashboard.

## 3. FIM Event Validation

Tested file activity on both endpoints to confirm that Wazuh detected changes within the monitored directories.

| Test Activity | Windows Endpoint | Linux Endpoint |
|---|---|---|
| File Creation | Verified | Verified |
| File Modification | Verified | Verified |
| File Deletion | Verified | Verified |

Reviewed the generated alerts in the Wazuh Dashboard to confirm that file changes were detected and associated with the correct endpoint.

## Project Status

**Completed**

Successfully configured real-time File Integrity Monitoring on both Windows and Linux endpoints. Tested file creation, modification, and deletion and verified that Wazuh generated corresponding security events.

