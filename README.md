# SOC Analyst Internship Project – CYART

## Overview
This repository contains practical cybersecurity lab activities and SOC workflow simulations completed during my cybersecurity internship at CYART. The project demonstrates hands-on experience in log analysis, threat intelligence integration, alert triage, incident response, evidence preservation, escalation handling, and full SOC workflow simulation using industry-standard cybersecurity tools.

The labs were performed inside controlled virtual environments for educational and research purposes only.


# Internship Organization

**Organization:** CYART  
**Role:** Cybersecurity Intern  
**Domain:** SOC Operations, Threat Detection, Incident Response, and Digital Forensics

---

# Project Modules

## 1. Advanced Log Analysis

### Tools Used
- Elastic Security
- Security Onion
- Google Sheets

### Activities Performed
- Log ingestion and correlation
- Failed login analysis
- Detection of suspicious outbound traffic
- Anomaly detection rule creation
- GeoIP-based log enrichment

### Key Tasks
- Correlated Event ID 4625 failed login events with outbound DNS traffic
- Created Elastic detection rule for high-volume outbound transfers
- Tested mock file transfer activity
- Added geolocation data using Elastic GeoIP plugin

### Sample Detection
| Timestamp | Event ID | Source IP | Destination IP | Notes |
|-----------|----------|------------|----------------|-------|
| 2025-08-18 12:00:00 | 4625 | 192.168.56.105 | 8.8.8.8 | Suspicious DNS request |

### Skills Learned
- SIEM log correlation
- Threat detection engineering
- Event analysis
- Elastic rule creation

---

# 2. Threat Intelligence Integration

### Tools Used
- Wazuh
- AlienVault OTX
- TheHive

### Activities Performed
- Threat feed integration
- IOC matching and enrichment
- Threat hunting operations

### Key Tasks
- Imported AlienVault OTX threat feeds into Wazuh
- Enriched alerts using IP reputation data
- Conducted MITRE ATT&CK T1078 threat hunting

### Sample Alert Enrichment
| Alert ID | IP | Reputation | Notes |
|----------|----|-------------|------|
| 003 | 192.168.56.104 | Malicious (OTX) | Linked to C2 server |

### Skills Learned
- Threat intelligence analysis
- IOC validation
- Threat hunting techniques
- Alert enrichment workflows

---

# 3. Incident Escalation Practice

### Tools Used
- TheHive
- Google Docs
- Splunk Phantom

### Activities Performed
- Incident escalation simulation
- SITREP drafting
- Workflow automation

### Key Tasks
- Created high-priority TheHive cases
- Escalated incidents to Tier 2 analysts
- Developed automated alert assignment workflows
- Prepared incident situation reports

### Skills Learned
- Incident management
- SOC escalation procedures
- Security orchestration
- Incident documentation

---

# 4. Alert Triage with Threat Intelligence

### Tools Used
- Wazuh
- VirusTotal
- AlienVault OTX

### Activities Performed
- Alert investigation
- IOC validation
- Threat intelligence correlation

### Sample Alert
| Alert ID | Description | Source IP | Priority | Status |
|----------|-------------|------------|----------|--------|
| 004 | Suspicious PowerShell Execution | 192.168.56.101 | High | Open |

### Skills Learned
- Alert triage workflows
- Threat validation
- IOC analysis
- Security event investigation

---

# 5. Evidence Preservation and Analysis

### Tools Used
- Velociraptor
- FTK Imager
- SHA256

### Activities Performed
- Volatile data collection
- Memory acquisition
- Evidence hashing
- Chain-of-custody documentation

### Commands Used
```bash
SELECT * FROM netstat
SELECT * FROM Artifact.Windows.Memory.Acquisition
sha256sum memorydump.raw
```

### Sample Evidence Documentation
| Item | Description | Collected By | Date | Hash Value |
|------|-------------|--------------|------|------------|
| Memory Dump | Server-Y Dump | SOC Analyst | 2025-08-18 | SHA256 Hash |

### Skills Learned
- Digital forensics
- Evidence preservation
- Memory acquisition
- Evidence integrity verification

---

# 6. Capstone Project – Full SOC Workflow Simulation

### Tools Used
- Metasploit Framework
- Wazuh
- CrowdSec
- TheHive
- Google Docs

### Activities Performed
- Attack simulation
- Detection and triage
- Response and containment
- Escalation and reporting

### Attack Simulation
- Exploited Samba vulnerability using Metasploit:
```bash
use exploit/multi/samba/usermap_script
```

### Detection and Triage
| Timestamp | Source IP | Alert Description | MITRE Technique |
|-----------|------------|-------------------|-----------------|
| 2025-08-18 14:00:00 | 192.168.1.101 | Samba exploit | T1210 |

### Response Actions
- Isolated compromised VM
- Blocked attacker IP using CrowdSec
- Verified containment using ping tests
- Escalated incident to Tier 2 using TheHive

### Skills Learned
- SOC operations workflow
- Attack simulation
- Incident response
- Security monitoring
- Threat containment
- Case escalation

---

# Key Learning Outcomes

- Security Operations Center (SOC) workflows
- SIEM monitoring and log analysis
- Threat hunting and IOC validation
- Digital forensics and evidence handling
- Incident response procedures
- Threat intelligence integration
- Vulnerability assessment and exploitation
- Security automation and orchestration

---

# Technologies and Platforms

| Category | Technologies |
|----------|--------------|
| SIEM & Monitoring | Wazuh, Elastic Security, Security Onion |
| Threat Intelligence | AlienVault OTX, VirusTotal |
| Incident Response | TheHive, CrowdSec |
| Offensive Security | Metasploit Framework, Nmap |
| Digital Forensics | Velociraptor, FTK Imager |
| Virtualization | VirtualBox |

---

# Disclaimer

This project was conducted strictly inside isolated virtual lab environments for educational, training, and research purposes only. No real systems, production environments, or external networks were targeted.

---

# Author

## Faizan Majeed
Cybersecurity Intern at CYART  
BCA Student | SOC Analyst Enthusiast | Incident Response & Threat Hunting Learner
