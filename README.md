# Open-Source SIEM — Enterprise Threat Monitoring

A full-stack, open-source Security Information and Event Management (SIEM) system built using the **ELK Stack (OpenSearch)** and **Wazuh** for real-time log aggregation and advanced threat detection across enterprise networks and endpoints.

## 🚀 Overview

This repository contains the deployment configuration and custom detection rules for a scalable SIEM environment. The deployment relies on modern containerization (`docker-compose`) to spin up Wazuh Indexer, Wazuh Manager, and Wazuh Dashboard. It parses OS-level events, system logs, and network traffic, applying custom intelligent rulesets to map against the MITRE ATT&CK framework.

### Features
- **Real-Time Log Aggregation:** Centralized parsing of Sysmon, Windows Event Logs, Linux auditd, and network alerts.
- **Custom Detection Engineering:** Advanced rulesets explicitly crafted for zero-day lateral movement, privilege escalation, and active data exfiltration scenarios.
- **Automated Deployment:** Quick spin-up of the entire SIEM stack via `docker-compose.yml`.
- **Dashboard Visibility:** Granular visualization of threats and alerts inside the Wazuh Dashboard interface.

## 📁 Repository Structure

```text
.
├── docker-compose.yml           # Deployment configuration for the SIEM platform
├── README.md                    # Project documentation
└── rules                        # Custom threat detection rules (Wazuh XML format)
    ├── data_exfiltration.xml    # Rules targeting T1560, T1567, T1197
    ├── lateral_movement.xml     # Rules targeting PtH, PsExec, WMI abuse
    └── privilege_escalation.xml # Rules targeting Scheduled tasks, Audit clearing, etc.
```

## 🛠️ Usage & Deployment

### Prerequisites
- Docker Engine >= 20.10.x
- Docker Compose >= 2.0.0
- At least 4GB of RAM allocated to Docker.

### Running the SIEM

1. Map the kernel setting for the indexer:
   ```bash
   sysctl -w vm.max_map_count=262144
   ```

2. Start the SIEM Stack:
   ```bash
   docker-compose up -d
   ```

3. The custom rules are automatically mapped into the Wazuh Manager at `/var/ossec/etc/rules`. Restart the manager if you edit rules on the fly:
   ```bash
   docker-compose restart wazuh.manager
   ```

4. Access the Dashboard at `https://localhost` (Default credentials: `admin` / `SecretPassword`).

## 🛡️ Custom Detection Rules Highlights

- **Lateral Movement:** Detects Pass-the-Hash (PtH) usage via Event ID 4624 (Logon Type 9), remote PsExec service installations, and suspicious remote WMI execution triggering processes. 
- **Privilege Escalation:** Flags unexpected systemic Scheduled Task creation, defensive evasion via Windows Security Audit Log clearing, and suspicious interactive processes running under `NT AUTHORITY\SYSTEM`.
- **Data Exfiltration:** Identifies the execution of mass archiving tools (Rar, 7z) with recursive archiving flags, unauthorized cloud sync utilities (Rclone, Mega), and suspicious automated BITS transfer jobs.

## 🤝 Contribution
Feel free to open issues or contribute PRs with new detection logic. Wait for the pipeline checks to pass before merging.

*Disclaimer: This repository is for research, portfolio demonstration, and defensive engineering purposes.*
