Project 01: Windows Authentication Monitoring and Investigation with Wazuh
Project Overview

This project demonstrates hands-on Security Operations Center (SOC) investigation skills using Wazuh, Windows Security Event Logs, Sysmon, and Kali Linux.
The objective was to generate controlled authentication activity, monitor Windows security events, correlate logon and logoff sessions, and examine process-creation telemetry.

Lab Architecture 

Component	Role	                        IP Address
Windows 10	Monitored endpoint	        192.168.56.101
Kali Linux	Authentication test machine	192.168.56.102
Ubuntu Server	Wazuh manager	                192.168.56.10
pfSense	        Lab network gateway              192.168.56.1

Tools and Technologies
Wazuh SIEM

Windows Security Event Logging

Sysmon

Kali Linux

SMB authentication

NTLM

VirtualBox

Investigation Scenarios

1. Failed Authentication
Generated a controlled failed SMB login and investigated Windows Event ID 4625.

Identified the source IP and workstation.

Examined Logon Type 3.

Reviewed authentication failure status and substatus.

Verified Wazuh detection using Rule ID 60122.

2. Successful Authentication
Generated a successful SMB login and investigated Windows Event ID 4624.

Identified the authenticated account.

Verified the source IP.

Examined network authentication details.

Confirmed Wazuh event collection.

3. Session Correlation
Correlated Windows Event IDs 4624 and 4634 using Logon ID 0x778B03.

This demonstrated how analysts can associate successful authentication with the corresponding session termination event.

4. Process-Creation Monitoring
Investigated Windows Event ID 4688 and Wazuh Rule ID 67027.

Examined:

New process name and executable path.

Parent process.

Creator account and security context.

Command-line information.

Key Skills Demonstrated

Windows authentication event analysis.

Failed and successful logon investigation.

Network logon identification.

Windows event correlation.

Wazuh SIEM monitoring.

Process ancestry analysis.

Basic security event triage.

Evidence collection and technical documentation.

Evidence
See the screenshots/ directory for Windows event logs, Kali test activity, and Wazuh event records.

See investigations/ for the detailed investigation report.

Investigation Report
Windows Authentication Investigation Report

Important Note
All authentication tests were conducted in an isolated home lab using controlled test accounts and authorized systems. No real-world compromise was attempted or established.

