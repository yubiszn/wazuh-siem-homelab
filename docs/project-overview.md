
# Wazuh SIEM Homelab – Project Overview

## Project Summary

This project involved deploying and configuring a centralized Security Information and Event Management (SIEM) environment using Wazuh to monitor Windows and Linux endpoints, collect security telemetry, detect suspicious activity, and automate incident response.

The lab demonstrates practical experience in SIEM administration, endpoint monitoring, security event analysis, file integrity monitoring, custom detection rule development, and automated incident response.

## Project Objectives

- Deploy a centralized Wazuh SIEM environment.
- Integrate Windows and Linux endpoints using Wazuh Agents.
- Configure Sysmon to collect detailed endpoint security telemetry.
- Centralize and analyze security events through Wazuh Archives.
- Develop a custom SOC dashboard for endpoint monitoring.
- Configure real-time File Integrity Monitoring (FIM).
- Develop custom detection rules for suspicious authentication activity.
- Implement automated incident response using Wazuh Active Response.

## Lab Environment

The environment consists of three virtual machines deployed using Oracle VirtualBox.

| Virtual Machine | Operating System | Role |
|---|---|---|
| Wazuh-Server | Ubuntu Server 24.04 LTS | Centralized SIEM management, indexing, and dashboard |
| Wazuh-Windows-Endpoint | Windows 11 Pro | Windows endpoint monitoring and security event collection |
| Wazuh-Linux-Endpoint | Ubuntu Server 24.04 LTS | Linux endpoint monitoring and security event collection |

All three virtual machines were connected through a dedicated VirtualBox NAT Network to support communication between the Wazuh server and monitored endpoints.

## Implemented Security Capabilities

### Centralized Security Monitoring
- Deployed Wazuh Manager, Indexer, and Dashboard.
- Connected Windows and Linux endpoints through Wazuh Agents.
- Enabled archive logging and configured Filebeat to collect archived events.
- Created a Wazuh Archives data view for security event analysis.

### Endpoint Telemetry Collection
- Installed Sysmon on the Windows endpoint.
- Installed Sysmon for Linux on the Linux endpoint.
- Configured Wazuh to collect and analyze endpoint security events.
- Reviewed authentication and account management activity.

### Security Dashboard & Event Analysis
- Created a custom dashboard named Ayub - SOC Activity Overview.
- Built visualizations for failed Windows logons, Windows account changes, and Linux failed SSH authentication activity.
- Investigated security alerts, timestamps, severity levels, and event details.

### File Integrity Monitoring
- Configured real-time FIM on Windows and Linux endpoints.
- Monitored designated directories for file creation, modification, and deletion.
- Verified file integrity events through the Wazuh Dashboard.

### Custom Detection & Incident Response
- Developed custom Wazuh rules for suspicious security activity.
- Implemented SSH brute-force detection using repeated authentication failures from the same source IP.
- Created and tested a Windows Guest account detection rule.
- Configured Wazuh Active Response using the `firewall-drop` command.
- Verified automated IP blocking through iptables and restored connectivity after testing.

## Tools & Technologies

- **SIEM:** Wazuh 4.14
- **Operating Systems:** Ubuntu Server 24.04 LTS, Windows 11 Pro
- **Virtualization:** Oracle VirtualBox
- **Endpoint Telemetry:** Wazuh Agents, Sysmon, Sysmon for Linux
- **Log Collection:** Windows Event Logs, Linux Authentication Logs, Wazuh Archives, Filebeat
- **Security Monitoring:** Wazuh Dashboard, Custom Visualizations
- **Detection:** Wazuh Custom Rules, MITRE ATT&CK
- **Incident Response:** Wazuh Active Response, firewall-drop, iptables
- **Administration:** PowerShell, Bash, Linux Command Line

## Project Status

**Completed**

All project components were deployed, configured, and tested within the isolated homelab environment. Endpoint monitoring, security event collection, file integrity monitoring, custom detection rules, and automated incident response were successfully demonstrated.

## Scope & Disclaimer

This project is an isolated personal homelab developed for educational and professional portfolio purposes. It demonstrates selected enterprise SIEM, endpoint monitoring, threat detection, and incident response practices and does not represent a production deployment. All testing was performed within the lab environment.

