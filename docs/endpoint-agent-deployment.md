# Endpoint Agent Deployment

## Overview

Deployed and configured Wazuh Agents on Windows and Linux endpoints to forward endpoint security data to the centralized Wazuh server.

Both agents were connected to the Wazuh Manager, allowing endpoint activity to be monitored and analyzed through the Wazuh Dashboard.

## Endpoint Environment

| Endpoint | Operating System | Hostname | IP Address | Wazuh Agent Name |
|---|---|---|---|---|
| Windows Endpoint | Windows 11 Pro | Wazuh-Win11 | 10.0.2.5 | ayub-windows |
| Linux Endpoint | Ubuntu Server 24.04.5 LTS | wazuh-linux | 10.0.2.6 | ayub-linux |

**Wazuh Manager Address:** `10.0.2.4`

## 1. Linux Endpoint Configuration

- Deployed the Ubuntu Server virtual machine.
- Connected the endpoint to the VirtualBox `ADLab-Network`.
- Configured SSH access through VirtualBox NAT port forwarding.
- Verified SSH connectivity from the Windows host.
- Installed the Wazuh Agent on the Linux endpoint.
- Configured the Wazuh Manager address as `10.0.2.4`.
- Registered the agent using the name `ayub-linux`.
- Enabled and started the Wazuh Agent service.
- Verified that the Linux endpoint connected to the Wazuh Manager.

## 2. Windows Endpoint Configuration

- Deployed the Windows 11 Pro virtual machine.
- Connected the endpoint to the VirtualBox `ADLab-Network`.
- Installed the Wazuh Agent on the Windows endpoint.
- Configured the Wazuh Manager address as `10.0.2.4`.
- Registered the agent using the name `ayub-windows`.
- Started the Wazuh Agent service.
- Verified that the Windows endpoint connected to the Wazuh Manager.

## 3. Agent Connectivity Validation

Verified both endpoint agents through the Wazuh Dashboard.

| Agent | Endpoint | Connection Status |
|---|---|---|
| ayub-windows | Windows 11 Pro | Active |
| ayub-linux | Ubuntu Server 24.04.5 LTS | Active |

- Confirmed both agents appeared in the Wazuh agent management interface.
- Verified that both agents reported an active connection.
- Confirmed Linux endpoint events appeared in Wazuh Archives.

## Project Status

**Completed**

Successfully deployed and connected both Windows and Linux Wazuh Agents to the centralized Wazuh Manager. Verified agent connectivity and endpoint event collection.
