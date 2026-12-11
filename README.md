# Project 01: Windows Authentication Monitoring and Investigation with Wazuh

## 1. Project Overview

This project demonstrates hands-on Security Operations Center (SOC) investigation skills using Wazuh, Windows Security Event Logs, Sysmon, and Kali Linux.

The objective was to generate controlled authentication activity, monitor Windows security events, correlate logon and logoff sessions, and examine process-creation telemetry.

## 2. Lab Architecture

| Component | Role | IP Address |
|---|---|---|
| Windows 10 | Monitored endpoint | 192.168.56.101 |
| Kali Linux | Authentication test machine | 192.168.56.102 |
| Ubuntu Server | Wazuh manager | 192.168.56.10 |
| pfSense | Lab network gateway | 192.168.56.1 |

## 3. Tools and Technologies

- Wazuh SIEM
- Windows Security Event Logging
- Sysmon
- Kali Linux
- SMB authentication
- NTLM
- VirtualBox

## 4. Investigation Scenarios

### 4.1 Failed Authentication

- Generated a controlled failed SMB login.
- Investigated Windows Event ID 4625.
- Identified the source IP and workstation.
- Validated Wazuh alert generation.

### 4.2 Successful Authentication

- Generated a successful SMB authentication.
- Investigated Windows Event ID 4624.
- Examined network logon activity.
- Validated authentication visibility in Wazuh.

### 4.3 Session Correlation

- Investigated Windows Event ID 4634.
- Correlated successful logon and logoff events.
- Used matching Logon IDs to establish session relationships.

### 4.4 Process Creation Monitoring — Event ID 4688

Windows Security Event ID 4688 records process creation activity.

**Observed event:**
- Event Record ID: `21206`
- Timestamp: December 7, 2026, 11:52:01 PM
- Endpoint: `SOC-WINDOW10`
- New process: `C:\Windows\System32\taskhostw.exe`
- Parent process: `C:\Windows\System32\svchost.exe`
- Process ID: `0x2b40`
- Creator process ID: `0x4ac`
- Creator account: `SOC-WINDOW10$`
- Security context: `LOCAL SYSTEM` (`S-1-5-18`)
- Mandatory integrity level: System (`S-1-16-16384`)

**Wazuh validation:**

Wazuh received the corresponding Event ID 4688 record from the Windows endpoint. The Windows event and Wazuh event share Record ID `21206` and matching process details.

**Investigation assessment:**

The event documents process creation under the LOCAL SYSTEM security context. The observed parent-child relationship and executable path provide useful investigative context. This event alone does not establish malicious activity or prove the process is harmless.
### Process Creation Evidence

- [Windows Event 4688 — Record ID 21206](Screenshots/09-windows-process-creation-4688.png)
- [Wazuh Event 4688 — Process Details](Screenshots/12-wazuh-process-creation-4688.png)
- [Wazuh Event 4688 — Additional Fields](Screenshots/12a-wazuh-process-creation-4688-02.png)
  
## 5. Key Skills Demonstrated

- Windows authentication analysis
- Security event investigation
- SIEM alert monitoring
- Logon session correlation
- Windows process-creation analysis
- Basic endpoint investigation
- Security event interpretation

## 6. Conclusion

This project demonstrated practical Windows security monitoring and investigation using Wazuh.

The controlled exercises validated the collection of failed and successful authentication events, logon session correlation, and process-creation telemetry.

No actual compromise was established during this controlled investigation.
