
# Security Dashboard & Event Analysis

## Overview

Created a custom Wazuh dashboard to provide centralized visibility into selected Windows and Linux security events. Used Wazuh Archives to review endpoint activity, investigate authentication failures, and monitor account-related events.

## Dashboard Configuration

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh 4.14.11 |
| Dashboard Name | Ayub - SOC Activity Overview |
| Data Source | Wazuh Archives |
| Data View | `wazuh-archives` |
| Time Field | `timestamp` |
| Monitored Endpoints | Windows 11 Pro and Ubuntu Server 24.04.5 LTS |

## 1. Wazuh Archives Data View

Configured the `wazuh-archives` data view to access archived security events in the Wazuh Dashboard.

- Enabled archive logging on the Wazuh Manager.
- Configured Filebeat to forward archived events to the Wazuh Indexer.
- Created the `wazuh-archives` data view.
- Selected `timestamp` as the time field.
- Queried archived events to review endpoint activity.

## 2. Custom SOC Dashboard

Created a custom dashboard named **Ayub - SOC Activity Overview**.

Added visualizations to monitor selected security activity across the Windows and Linux endpoints.

| Visualization | Monitoring Purpose |
|---|---|
| Failed Windows Logon | Displays failed Windows authentication attempts. |
| Windows Account Changes Over Time | Tracks Windows account management activity. |
| Linux Failed SSH Authentication Activity | Displays failed SSH authentication activity on the Linux endpoint. |

## 3. Security Event Analysis

Used Wazuh Archives and dashboard visualizations to review endpoint security activity.

- Examined failed Windows logon events.
- Reviewed Windows account management activity.
- Investigated failed Linux SSH authentication attempts.
- Reviewed event timestamps and details.
- Compared activity across the monitored endpoints.

## 4. Dashboard Validation

- Confirmed that archived endpoint events were available in the Wazuh Dashboard.
- Verified that the dashboard visualizations displayed collected security activity.
- Confirmed that Windows and Linux event data could be queried and reviewed.

## Project Status

**Completed**

Successfully configured the Wazuh Archives data view and created a custom SOC dashboard to visualize and investigate selected Windows and Linux security events.

