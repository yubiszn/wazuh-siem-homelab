# Infrastructure Blueprint

## Overview

The Wazuh SIEM homelab consists of three virtual machines deployed using Oracle VirtualBox. The environment provides centralized security monitoring across Windows and Linux endpoints through a dedicated Wazuh server.

The infrastructure was designed to isolate lab systems while allowing communication between the Wazuh server and monitored endpoints.

## Virtual Machine Architecture

| Virtual Machine | Operating System | Role |
|---|---|---|
| Wazuh-Server | Ubuntu Server 24.04.5 LTS | Centralized SIEM server |
| Wazuh-Windows-Endpoint | Windows 11 Pro | Windows security event collection and monitoring |
| Wazuh-Linux-Endpoint | Ubuntu Server 24.04.5 LTS | Linux security event collection and monitoring |

## Network Architecture

All three virtual machines were connected to the VirtualBox NAT Network named `ADLab-Network`.

The Wazuh server was configured with an additional NAT adapter to provide internet connectivity for installation and updates.

| Virtual Machine | Network Interface | IP Address | Purpose |
|---|---|---|---|
| Wazuh-Server | enp0s3 | 10.0.2.4 | Endpoint communication |
| Wazuh-Server | enp0s8 | 10.0.3.15 | NAT connectivity |
| Wazuh-Windows-Endpoint | Ethernet | 10.0.2.5 | Endpoint communication |
| Wazuh-Linux-Endpoint | enp0s3 | 10.0.2.6 | Endpoint communication |
| Wazuh-Linux-Endpoint | enp0s8 | 10.0.3.15 | NAT connectivity |

**Note:** The Wazuh server and Linux endpoint used separate network adapters for endpoint communication and NAT connectivity. Their interface addresses were configured independently within their respective virtual machines.

## Network Configuration

- Created and configured the VirtualBox NAT Network `ADLab-Network`.
- Connected the Wazuh server and both endpoints to the dedicated NAT Network.
- Configured an additional NAT adapter on the Wazuh server and Linux endpoint.
- Verified network communication between the Wazuh server and monitored endpoints.
- Configured SSH access to the Linux systems through VirtualBox NAT port forwarding.
- Configured host access to the Wazuh Dashboard through port forwarding.

## Remote Access

SSH access was configured to administer the Ubuntu-based virtual machines from the Windows host.

| System | Host Address | Forwarded Port | Guest Port |
|---|---|---|---|
| Wazuh-Server | 127.0.0.1 | 2222 | 22 |
| Wazuh-Linux-Endpoint | 127.0.0.1 | 2223 | 22 |

The Wazuh Dashboard was accessed from the Windows host through the configured HTTPS port forwarding.

## Wazuh Architecture

The Wazuh environment uses a centralized architecture:

- **Wazuh Manager:** Receives endpoint data, analyzes events, and generates security alerts.
- **Wazuh Indexer:** Stores and indexes collected security data.
- **Wazuh Dashboard:** Provides a centralized interface for security monitoring, alert investigation, and visualization.
- **Wazuh Agents:** Collect and forward endpoint security events from Windows and Linux systems.
- **Sysmon:** Provides detailed endpoint telemetry for security monitoring and investigation.
- **Filebeat:** Forwards archived Wazuh event data to the Wazuh Indexer.

## Infrastructure Validation

- Verified virtual machine network configuration.
- Confirmed endpoint communication with the Wazuh server.
- Tested SSH connectivity from the Windows host.
- Verified Wazuh Agent connectivity.
- Confirmed access to the Wazuh Dashboard.
- Validated centralized security event collection.

## Project Status

**Completed**

The three virtual machines were successfully deployed and configured. Network connectivity, remote administration, and centralized Wazuh communication were verified within the lab environment.
