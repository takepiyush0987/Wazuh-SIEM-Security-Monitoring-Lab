# Wazuh SIEM & Security Monitoring Lab

## Project Overview

This project demonstrates the deployment and configuration of **Wazuh SIEM** in an isolated three-VM VirtualBox lab environment.

The lab focuses on endpoint monitoring, real-time File Integrity Monitoring (FIM), security event investigation, MITRE ATT&CK mapping, Syslog integration, and custom detection rule development.

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox 7.2.4 |
| SIEM Server | Ubuntu Server 24.04.5 LTS |
| SIEM Platform | Wazuh 4.14.11 |
| Monitored Endpoint | Kali Linux Rolling 2026.3 |
| Legacy Target | Metasploitable 2 |
| Network | VirtualBox Host-Only |

## Project Objectives

- Deploy Wazuh in All-in-One mode.
- Configure persistent host-only networking.
- Enroll Kali Linux as a Wazuh agent.
- Configure real-time File Integrity Monitoring.
- Investigate authentication and system security events.
- Understand MITRE ATT&CK mappings.
- Integrate Metasploitable 2 through Syslog forwarding.
- Develop and validate a custom Wazuh detection rule.

## Tasks Completed

### 1. Wazuh Server Installation
- Installed Wazuh Manager, Indexer, and Dashboard.
- Verified services and dashboard access.

### 2. Network Configuration
- Configured host-only networking.
- Implemented a persistent static IP using Netplan.

### 3. Kali Linux Agent Integration
- Installed and registered Wazuh Agent.
- Verified agent connectivity and active status.

### 4. File Integrity Monitoring (FIM)
- Configured a custom monitored directory.
- Tested file modification and deletion.
- Verified alerts using Rule IDs 550 and 553.

### 5. Security Events Investigation
- Investigated authentication, PAM, sudo, and systemd events.
- Explored MITRE ATT&CK mappings T1070.004 and T1485.

### 6. Metasploitable 2 Syslog Integration
- Configured UDP Syslog forwarding on port 514.
- Enabled Wazuh archive logging.
- Created and validated custom detection Rule ID 100100.
- Verified the alert in Wazuh Dashboard.

## Tools & Technologies

- Wazuh SIEM
- Kali Linux
- Ubuntu Server
- Metasploitable 2
- Oracle VirtualBox
- Netplan
- Syslog
- tcpdump
- Netcat
- Linux Command Line
- XML-based Wazuh Rules
- MITRE ATT&CK

## Project Report

The complete project documentation, including configuration steps, commands, explanations, validation results, and findings, is available below.

**[View / Download the Complete Project Report (PDF)](Wazuh_SIEM_Security_Monitoring_Lab_Project3_Final.pdf)**

## Skills Demonstrated

- SIEM Deployment and Administration
- Linux System Administration
- Endpoint Monitoring
- File Integrity Monitoring
- Log Analysis and Investigation
- Syslog Forwarding
- Custom Detection Rule Development
- Network Troubleshooting
- MITRE ATT&CK Mapping

## Lab Disclaimer

All activities were performed in a self-owned, isolated VirtualBox lab environment for educational and cybersecurity learning purposes. Metasploitable 2 is intentionally vulnerable and should never be exposed to untrusted networks.

## Author

**Piyush Kumar**

Cybersecurity Learner

- GitHub: [takepiyush0987](https://github.com/takepiyush0987)
- LinkedIn: [Piyush Kumar](https://www.linkedin.com/in/piyush-kumar-929a8a405/)


## Project Screenshots & Evidence

The following screenshots demonstrate the practical implementation, configuration, and verification of the Wazuh SIEM and Security Monitoring Lab.

### 01. Wazuh Dashboard Overview



The Wazuh Dashboard provides a centralized interface for security monitoring, event analysis, and visibility into the deployed SIEM environment.

### 02. Agent Management



Displays the Wazuh Agent Management interface, showing registered endpoint agents and their connection status.

### 03. Kali Linux Agent Status



Confirms that the Wazuh agent service is running successfully on Kali Linux and is configured to communicate with the Wazuh Manager.

### 04. File Integrity Monitoring Configuration



Shows the File Integrity Monitoring (FIM) configuration for the custom monitored directory `/opt/wazuh-fim-lab`, including real-time monitoring settings.

### 05. FIM File Creation Detection



Demonstrates the detection of a newly created file inside the monitored directory through Wazuh File Integrity Monitoring.

### 06. FIM File Modification Detection



Shows Wazuh detecting a file integrity change, generating an alert under Rule ID 550 with Level 7 severity.

### 07. FIM File Deletion Detection



Demonstrates the detection of file deletion within the monitored directory, generating a Wazuh security event under Rule ID 553.

### 08. Metasploitable 2 Syslog Configuration



Shows the Syslog forwarding configuration on Metasploitable 2, directing system logs to the Wazuh Manager at `192.168.56.102`.

### 09. Syslog Ingestion Verification



Demonstrates successful Syslog packet transmission from Metasploitable 2 to the Wazuh Manager over UDP port 514, verified using tcpdump.

### 10. Custom Detection Rule Configuration



Displays the custom Wazuh detection rule (Rule ID 100100) configured in `local_rules.xml` to identify specific Metasploitable 2 Syslog test messages.

### 11. Custom Detection Alert



Shows the custom detection alert generated by Wazuh after receiving the matching Syslog test message. The alert uses Rule ID 100100 with Level 5 severity.
