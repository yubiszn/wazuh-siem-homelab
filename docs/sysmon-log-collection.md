
# Sysmon Log Collection

## Overview

Configured Sysmon on Windows and Linux endpoints to collect detailed system activity and security telemetry. Integrated endpoint event collection with Wazuh to centralize security data for monitoring, analysis, and investigation.

## Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh 4.14.11 |
| Windows Endpoint | Windows 11 Pro |
| Linux Endpoint | Ubuntu Server 24.04.5 LTS |
| Windows Monitoring | Sysmon |
| Linux Monitoring | Sysmon for Linux |
| Log Collection | Wazuh Agents, Windows Event Channels, Wazuh Archives |

## 1. Windows Sysmon Installation

- Downloaded Sysmon from Microsoft Sysinternals.
- Downloaded and configured the Sysmon Modular configuration.
- Installed Sysmon on the Windows endpoint.
- Verified that the Sysmon service was running.
- Confirmed that Sysmon events were being generated in the Windows Event Viewer.

## 2. Windows Sysmon Event Collection

Configured the Windows Wazuh Agent to collect Sysmon events from the Windows Event Channel.

Updated the agent configuration file:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

Added the following configuration:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

- Saved the updated agent configuration.
- Restarted the Wazuh Agent service.
- Verified that Windows Sysmon events appeared in Wazuh Archives.

## 3. Linux Sysmon Installation

- Installed Sysmon for Linux on the Ubuntu endpoint.
- Configured Sysmon for Linux event collection.
- Verified that the Sysmon service was running.
- Confirmed that Linux Sysmon events were being generated.
- Verified that collected Linux endpoint events appeared in Wazuh.

## 4. Event Collection Validation

Reviewed collected endpoint telemetry through the Wazuh Dashboard.

**Windows Event Collection:**
- Verified Windows Sysmon events in Wazuh Archives.
- Reviewed collected event details and timestamps.

**Linux Event Collection:**
- Verified Linux Sysmon event collection.
- Reviewed collected event details.
- Confirmed Linux endpoint telemetry was available for analysis.

## 5. SOC Dashboard Integration

Created a custom Wazuh dashboard named **Ayub - SOC Activity Overview**.

Developed the following visualizations:

| Visualization | Purpose |
|---|---|
| Failed Windows Logon | Displays failed Windows authentication activity. |
| Windows Account Changes Over Time | Visualizes Windows account management activity. |
| Linux Failed SSH Authentication Activity | Displays failed Linux SSH authentication events. |

The dashboard provides a centralized view of selected Windows and Linux security activity.

## Project Status

**Completed**

Successfully installed and configured Sysmon on both endpoints, integrated event collection with Wazuh, verified collected telemetry, and created a custom SOC dashboard for security monitoring.

