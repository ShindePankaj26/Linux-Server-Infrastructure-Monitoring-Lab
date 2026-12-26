# Linux Server Infrastructure Monitoring Lab

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%20Server-E95420?logo=ubuntu&logoColor=white)
![Zabbix](https://img.shields.io/badge/Monitoring-Zabbix-DC382D?logo=zabbix&logoColor=white)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-183A61?logo=virtualbox&logoColor=white)
![Bash](https://img.shields.io/badge/Scripting-Bash-4EAA25?logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Project-In%20Progress-orange)

## Project Overview

The **Linux Server Infrastructure Monitoring Lab** is a hands-on infrastructure administration project designed to deploy, configure, monitor, and troubleshoot Linux-based server environments.

The project focuses on centralized server monitoring using Zabbix, Linux system administration, resource utilization monitoring, network connectivity, storage management, automated health checks, and infrastructure troubleshooting.

The environment is built using Ubuntu Server virtual machines running on Oracle VirtualBox to simulate a small enterprise server infrastructure.

## Project Objectives

- Deploy and administer multiple Linux servers.
- Implement centralized infrastructure monitoring using Zabbix.
- Monitor CPU, memory, disk, network, and server availability.
- Configure SSH-based remote server administration.
- Monitor Linux system services and processes.
- Implement storage monitoring and management.
- Configure automated infrastructure alerts.
- Perform system troubleshooting and root cause analysis.
- Develop Bash scripts for infrastructure health monitoring.
- Document incidents, maintenance activities, and troubleshooting procedures.

## Infrastructure Architecture

### Virtual Machine Configuration

| Server | Operating System | IP Address | Purpose |
|---|---|---|---|
| Zabbix-Monitoring-Server | Ubuntu Server 24.04 LTS | 192.168.56.10 | Centralized monitoring |
| Ubuntu-Monitored-Server | Ubuntu Server 24.04 LTS | 192.168.56.20 | Linux server monitoring |

### Virtual Machine Resources

| Resource | Monitoring Server | Monitored Server |
|---|---:|---:|
| RAM | 5 GB | 3 GB |
| CPU | 2 Cores | 2 Cores |
| Storage | 40 GB | 25 GB |
| Virtualization | VirtualBox | VirtualBox |
| Network | NAT + Host-only | NAT + Host-only |

## Technology Stack

| Category | Technologies |
|---|---|
| Operating Systems | Ubuntu Server 24.04 LTS |
| Monitoring | Zabbix |
| Virtualization | Oracle VirtualBox |
| Networking | TCP/IP, SSH, DNS, Netplan |
| Storage Management | LVM, Linux Filesystems |
| Log Management | Journalctl, Rsyslog |
| Automation | Bash Scripting |
| Administration | Linux CLI, systemd, APT |
| Documentation | GitHub Markdown |

## Project Modules

### 1. Linux Server Deployment and Administration
- Ubuntu Server installation and configuration.
- Static IP configuration using Netplan.
- Linux user and group management.
- SSH remote administration.
- Package and service management.
- System resource monitoring.

### 2. Centralized Infrastructure Monitoring
- Zabbix Server installation and configuration.
- Zabbix Agent deployment.
- Linux server health monitoring.
- CPU, memory, disk, and network monitoring.
- Infrastructure dashboard configuration.

### 3. Infrastructure Alerting
- CPU utilization alerts.
- Memory utilization alerts.
- Disk space threshold alerts.
- Server availability alerts.
- Linux service failure alerts.

### 4. Storage Management
- Disk partitioning.
- Logical Volume Management (LVM).
- Filesystem management.
- Disk utilization monitoring.
- RAID configuration and failure simulation.

### 5. System Troubleshooting
- CPU and memory utilization investigation.
- Disk capacity troubleshooting.
- Linux service failure investigation.
- Network connectivity diagnostics.
- System log analysis.
- Root cause analysis and incident documentation.

### 6. Infrastructure Automation
- Bash-based system health checks.
- Disk utilization monitoring scripts.
- Automated monitoring reports.
- Preventive maintenance procedures.

## Repository Structure

```text
Linux-Server-Infrastructure-Monitoring-Lab/
│
├── README.md
│
├── architecture/
│   └── infrastructure-diagram.png
│
├── installation/
│   ├── ubuntu-server-installation.md
│   └── network-configuration.md
│
├── linux-administration/
│   ├── user-management.md
│   ├── service-management.md
│   └── package-management.md
│
├── monitoring/
│   ├── zabbix-server-setup.md
│   ├── zabbix-agent-setup.md
│   └── monitoring-alerts.md
│
├── storage-management/
│   ├── disk-management.md
│   ├── lvm-configuration.md
│   └── raid-simulation.md
│
├── troubleshooting/
│   ├── cpu-issues.md
│   ├── disk-issues.md
│   ├── network-issues.md
│   └── service-failures.md
│
├── automation/
│   ├── system-health.sh
│   └── disk-monitor.sh
│
├── incident-reports/
│   └── sample-incidents.md
│
└── screenshots/
    ├── virtual-machines.png
    ├── network-configuration.png
    └── zabbix-dashboard.png
```

## Implementation Roadmap

| Phase | Implementation | Status |
|---|---|---|
| Phase 1 | VirtualBox and Ubuntu Server deployment | In Progress |
| Phase 2 | Zabbix Server installation | Planned |
| Phase 3 | Zabbix Agent configuration | Planned |
| Phase 4 | Infrastructure monitoring dashboard | Planned |
| Phase 5 | Monitoring triggers and alerts | Planned |
| Phase 6 | Troubleshooting and failure simulation | Planned |
| Phase 7 | Automation and documentation | Planned |

## Expected Learning Outcomes

- Linux server administration and maintenance.
- Centralized infrastructure monitoring.
- Network and connectivity troubleshooting.
- Server resource and storage management.
- Infrastructure incident investigation.
- Monitoring alerts and service availability.
- Preventive maintenance and technical documentation.

## Author

**Pankaj Shinde**

Computer Engineering | Cybersecurity | Linux System Administration | Infrastructure Monitoring

- GitHub: [ShindePankaj26](https://github.com/ShindePankaj26)
- LinkedIn: [Pankaj Shinde](https://www.linkedin.com/in/pankaj-prakash-shinde-421889352/)

---

**Project Status:** In Progress

*This repository documents the practical implementation, configurations, monitoring results, troubleshooting scenarios, and learning outcomes of a Linux Server Infrastructure Monitoring Lab.*
