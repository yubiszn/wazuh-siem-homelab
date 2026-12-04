# Wazuh SIEM Deployment, Endpoint Monitoring & Incident Response

**Wazuh 4.14 | Ubuntu Server | Windows 11 | Linux | Sysmon | SIEM | File Integrity Monitoring | Custom Detection Rules | Active Response | VirtualBox**

## Project Overview

This project involves deploying and configuring a centralized Security Information and Event Management (SIEM) environment using Wazuh to monitor Windows and Linux endpoints, collect security telemetry, detect suspicious activity, and automate incident response.

The lab demonstrates practical skills in endpoint monitoring, security event collection and analysis, threat detection, file integrity monitoring, custom detection rule development, and automated response to suspicious network activity.

The environment consists of a centralized Wazuh server, a Windows endpoint, and a Linux endpoint. It simulates an enterprise security monitoring environment where endpoint activity is collected, analyzed, and investigated through a centralized dashboard.

## Technologies & Tools

- **Operating Systems:** Ubuntu Server 24.04 LTS, Windows 11 Pro
- **SIEM Platform:** Wazuh 4.14 (Manager, Indexer, Dashboard)
- **Virtualization:** Oracle VirtualBox
- **Endpoint Monitoring:** Wazuh Agents, Sysmon, Sysmon for Linux
- **Log Collection:** Windows Event Logs, Linux Authentication Logs, Sysmon Events, Wazuh Archives, Filebeat
- **Security Monitoring:** Security Event Analysis, Failed Authentication Monitoring, Windows Account Activity Monitoring
- **File Integrity Monitoring:** Wazuh FIM, Real-Time File Monitoring
- **Threat Detection:** Custom Wazuh Rules, SSH Brute-Force Detection, Windows Account Monitoring
- **Incident Response:** Wazuh Active Response, firewall-drop, iptables
- **Administration & Automation:** PowerShell, Bash, Linux Command Line

## Project Components

### 1. SIEM Infrastructure Deployment

- Deploy and configure a centralized Wazuh server using Ubuntu Server.
- Install and configure Wazuh Manager, Indexer, and Dashboard.
- Configure VirtualBox networking for Windows and Linux endpoints.
- Establish SSH access to the Wazuh server.
- Deploy and configure Windows and Linux endpoint virtual machines.
- Enable Wazuh archive logging and configure Filebeat archive collection.
- Create a Wazuh Archives data view for centralized event analysis.
- Verify Wazuh services and dashboard accessibility.

### 2. Endpoint Monitoring & Log Collection

- Install and configure Wazuh Agents on Windows and Linux endpoints.
- Establish agent connectivity with the centralized Wazuh server.
- Install and configure Sysmon on the Windows endpoint.
- Install and configure Sysmon for Linux.
- Configure the Windows Wazuh Agent to collect Sysmon events.
- Verify Windows and Linux endpoint telemetry in Wazuh Archives.
- Review collected security event details for monitoring and investigation.

### 3. Security Monitoring & SOC Dashboard

- Generate failed Windows logon attempts and investigate authentication events.
- Monitor Windows account management activity.
- Generate and review failed Linux SSH authentication attempts.
- Analyze security alerts, timestamps, severity levels, and event details.
- Create a custom Wazuh dashboard named Ayub - SOC Activity Overview.
- Develop visualizations for failed Windows logons, Windows account changes, and Linux failed SSH authentication activity.

### 4. File Integrity Monitoring (FIM)

- Configure real-time file integrity monitoring on Windows and Linux endpoints.
- Monitor the Windows `C:\CompanyData` directory.
- Monitor the Linux `/opt/company-data` directory.
- Generate file creation, modification, and deletion events.
- Verify FIM alerts and file activity details in the Wazuh Dashboard.
- Validate file integrity monitoring across both operating systems.

### 5. Custom Detection Rules & Threat Detection

- Develop custom Wazuh rules to identify suspicious security activity.
- Use AI assistance to help develop and refine custom detection rules.
- Reference existing Wazuh security rules when building custom detections.
- Configure a custom rule to detect repeated SSH authentication failures from the same source IP.
- Configure a detection threshold of three failed authentication events within a two-minute window.
- Map the SSH brute-force detection to MITRE ATT&CK technique T1110.
- Generate repeated SSH login failures and verify the resulting custom detection alert.
- Configure and test a Windows Guest account detection rule.
- Verify custom detection alerts in the Wazuh Dashboard.

### 6. Automated Incident Response

- Configure Wazuh Active Response using the `firewall-drop` command.
- Link Active Response to the custom SSH brute-force detection rule.
- Generate repeated SSH authentication failures to trigger automated IP blocking.
- Verify Active Response execution through Wazuh security events.
- Confirm that the suspicious source IP is blocked using iptables.
- Remove firewall DROP rules and verify that network connectivity is restored.

## Repository Structure

```text
wazuh-siem-homelab/
│
├── README.md
│
├── docs/
│   ├── project-overview.md
│   ├── infrastructure-blueprint.md
│   ├── wazuh-server-deployment.md
│   ├── endpoint-agent-deployment.md
│   ├── sysmon-log-collection.md
│   ├── security-dashboard.md
│   ├── file-integrity-monitoring.md
│   ├── custom-detection-rules.md
│   └── active-response.md
│
├── scripts/
│   └── custom-detection-rules/
│       └── local_rules.xml
│
└── screenshots/
    ├── phase-1-server-deployment/
    ├── phase-2-endpoint-deployment/
    ├── phase-3-sysmon-log-collection/
    ├── phase-4-file-integrity-monitoring/
    └── phase-6-detection-and-active-response/
```

**Status: Completed**

## Project Outcomes

This project demonstrates practical experience in:

- Deploying and administering a centralized SIEM platform.
- Monitoring Windows and Linux endpoints through Wazuh Agents.
- Collecting and analyzing endpoint security telemetry using Sysmon.
- Investigating authentication failures and account management activity.
- Building custom SOC dashboards and security visualizations.
- Configuring real-time file integrity monitoring.
- Developing custom detection rules for suspicious activity.
- Mapping security detections to MITRE ATT&CK.
- Implementing automated incident response and firewall-based IP blocking.
- Validating security detections and response actions through hands-on testing.
