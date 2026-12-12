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
