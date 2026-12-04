
# Active Response

## Overview

Configured Wazuh Active Response to automatically respond to repeated SSH authentication failures by blocking the source IP address through the `firewall-drop` command.

Integrated Active Response with the custom SSH brute-force detection rule to demonstrate automated incident response within the homelab environment.

## 1. Active Response Configuration

Configured the Wazuh Manager to trigger the `firewall-drop` command when custom rule `100101` generated an alert.

Updated `/var/ossec/etc/ossec.conf` with the following configuration:

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100101</rules_id>
</active-response>
```

Configuration details:

| Setting | Value | Purpose |
|---|---|---|
| Disabled | `no` | Enables the Active Response configuration |
| Command | `firewall-drop` | Executes firewall-based IP blocking |
| Location | `local` | Executes the response on the Wazuh Manager |
| Rule ID | `100101` | Links the response to the custom SSH brute-force detection |

- Enabled the Active Response configuration.
- Linked the response to custom rule `100101`.
- Configured the `firewall-drop` command.
- Restarted the Wazuh Manager to apply the configuration.

## 2. SSH Brute-Force Simulation

Generated repeated failed SSH authentication attempts against the Linux endpoint to trigger the custom detection rule.

- Performed multiple unsuccessful SSH login attempts.
- Verified that Wazuh generated the custom SSH brute-force alert.
- Confirmed that the detection triggered the configured Active Response.

## 3. Automated IP Blocking

Verified that Wazuh Active Response automatically blocked the source IP address associated with the repeated failed authentication attempts.

- Triggered the `firewall-drop` response.
- Inspected the firewall rules using `iptables`.
- Verified that a DROP rule was created for the source IP.
- Confirmed that the firewall block was applied.

## 4. Firewall Rule Removal & Connectivity Restoration

After validating the automated response, removed the temporary firewall DROP rules created during testing.

- Inspected the active firewall rules.
- Removed the test blocking rules.
- Verified that network connectivity was restored.
- Confirmed that the Linux endpoint was reachable again.

## 5. Incident Response Validation

| Test | Expected Result | Validation |
|---|---|---|
| Repeated SSH failures | Custom rule `100101` generates an alert | Verified |
| Active Response trigger | `firewall-drop` executes | Verified |
| Firewall inspection | Source IP DROP rule appears | Verified |
| Rule removal | Temporary DROP rule is removed | Verified |
| Connectivity test | Network communication is restored | Verified |

## Project Status

**Completed**

Successfully configured and tested Wazuh Active Response with the custom SSH brute-force detection rule. Verified automated firewall-based IP blocking, inspected the resulting firewall rules, and restored connectivity after testing.

