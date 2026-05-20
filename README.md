# SOC RDP Lab Troubleshooting & Detection Project

## Overview
This project simulates remote access and authentication monitoring in a vitrual SOC lab environment using Kali Linux, Windows 10, and Splunk.

The objective was to:
- Configure network connectivity between vitrual machines
- Enable and validate RDP access
- Attempt a simulated brute force authentication activity
- Analyze Windows Security Event Logs
- Investigate failed authentication attempts in Splunk
- Troubelshoot unsuccessful brute-force execution.
---
## Lab Environment: 

### Attacker Machine
- Kali Linux VM
### Target Machine
- Windows 10 VM
### SIEM Platform
- Splunk Enterprise
### Tools Used
- Crowbar
- RDP
- Windows Event Viewer
- Splunk
- Powershell

--
## Network Troubleshooting
Initial connectivity issues were identified when the Kali VM could not successfully ping the Windows VM while the Windows VM could ping Kali successfully.
## Root Cause 
Windows Firewallwas blocking inbound ICMP echo requests
## Resolution
Enabled ICMP inbound firewall rules on the Windows VM using Powershell:
'''powershell id="c3"
netsh advfirewall firewall add rule name="ICMP Allow incoming v4 echo request" protocol=icmpv4:8,any dir=in action=allow

--
## RDP Configuration
RDP was enabled successfully on the Windows VM
## Validation
Remote Desktop connectivity from Kali Linux to the Windows host was confirmed successfully using valid credentials.

--
## Brute Force Simulation
A simulated RDP breute force attempt was perfromed using Crowbar from Kali Linux
crowbar -b rpd -s 192.168.1.12/32 -u socuser -C passwords.txt
## Result
The attempt was unsuccessful. Potential factors investigated:
  - Network Level Authentication (NLA)
  - Windows Defender protections
  - RDP authentication handling
  - Firewall behavior
  - Account permissions
  - Account lockout policy

--
## Log Analysis
Windows Security Event Logs were forwarded into Splunk for analysis. Relevant Event IDs:
  - 4625: Failed Logon
  - 4624: Successful Logon

## SKILLS DEMONSTRATED
- Windows log analysis
- Network troubleshooting
- RDP Confirguration
- Splunk log ingestion
- Authentication event investigation
- Security monitoring
- Basic monitoring
- Besic detection engineering
- Virtual lab deployment

--
## Lessons Learned
This project reinforced:
- The importance of endpoint firewall configuration
- Windows authentication event analysis
- SIEM-based detection workflows
- Challenges associated with RDP brute forece testing in modern Windows environments.
