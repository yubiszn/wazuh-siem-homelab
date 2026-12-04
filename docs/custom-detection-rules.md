
# Custom Detection Rules

## Overview

Developed and tested custom Wazuh detection rules to identify suspicious authentication activity across the monitored endpoints. Configured a rule to detect repeated SSH authentication failures from the same source IP and tested Windows Guest account monitoring.

## 1. SSH Brute-Force Detection Rule

Created a custom Wazuh rule to detect repeated SSH authentication failures originating from the same source IP address.

**Detection Configuration**

| Setting | Value |
|---|---|
| Rule ID | `100101` |
| Severity Level | `10` |
| Frequency | 3 events |
| Timeframe | 120 seconds |
| Source IP Matching | Same source IP |
| MITRE ATT&CK | T1110 – Brute Force |

Added the following rule to the Wazuh Manager's `local_rules.xml` file:

```xml
<group name="local,syslog,sshd,authentication_failed,">
  <rule id="100101" level="10" frequency="3" timeframe="120">
    <if_matched_sid>5760</if_matched_sid>
    <same_srcip />
    <description>Ayub - Multiple SSH login failures observed from the same source IP.</description>
    <mitre>
      <id>T1110</id>
    </mitre>
    <group>authentication_failed,ssh_bruteforce,credential_access,</group>
  </rule>
</group>
```

- Configured the rule to evaluate repeated SSH authentication failures.
- Used the same source IP condition to correlate the failed attempts.
- Assigned severity level 10 to the detection.
- Mapped the detection to MITRE ATT&CK technique T1110.
- Validated the rule using repeated failed SSH login attempts.

## 2. Windows Guest Account Detection

Created and tested a custom detection rule to identify when the Windows Guest account was enabled.

- Enabled the Guest account on the Windows endpoint as a controlled test.
- Generated the corresponding Windows security event.
- Verified that Wazuh generated a custom detection alert.
- Reviewed the alert details in the Wazuh Dashboard.

**Detection Details**

| Setting | Value |
|---|---|
| Rule ID | `100100` |
| Description | Ayub - Windows Guest account enabled. |
| Agent | `ayub-windows` |

## 3. Detection Validation

Tested the custom detections to verify that Wazuh generated alerts for the intended activity.

| Detection | Test Activity | Result |
|---|---|---|
| SSH Brute-Force | Repeated failed SSH authentication attempts from the same source IP | Alert generated |
| Windows Guest Account | Enabled the Windows Guest account | Alert generated |

Reviewed the resulting alerts in the Wazuh Dashboard and confirmed that the detections identified the tested security activity.

## Project Status

**Completed**

Successfully developed and tested custom Wazuh detections for repeated SSH authentication failures and Windows Guest account activity. The SSH brute-force rule was mapped to MITRE ATT&CK T1110 and validated through controlled testing.

