# Windows-Server-Operations-Health-Check-and-Remediation-Lab
Windows Server operations lab focused on server health checks, security remediation, inventory reporting, AD/DNS/DHCP validation, and PowerShell automation.

# Windows Server Operations, Health Check and Remediation Lab

## Overview

This repository demonstrates a practical Windows Server operations and security health check framework designed for enterprise server administration environments.

The project focuses on server health reporting, Active Directory checks, DNS/DHCP validation, inventory visibility, vulnerability remediation workflows, and operational documentation using PowerShell and standard infrastructure administration practices.

It forms part of an Infrastructure Engineering portfolio aligned to Senior Server Engineer responsibilities including server management, compliance support, remediation, documentation, and operational reliability.

---

## Problem Statement

Enterprise server environments require consistent monitoring, documentation and remediation to remain secure, compliant and operationally stable.

Common operational challenges include:

* Limited visibility into server health
* Inconsistent Active Directory, DNS and DHCP checks
* Poor documentation of remediation actions
* Security health check findings without structured follow-up
* Missing or outdated inventory information
* Manual reporting processes
* Delayed root cause analysis after incidents

This project addresses those challenges by creating a repeatable server operations framework supported by PowerShell scripts, runbooks and reporting templates.

---

## Objective

The objective of this project is to demonstrate a structured approach to server operations by building practical tools and documentation for:

* Windows Server health checks
* Active Directory validation
* DNS and DHCP service checks
* Security remediation workflows
* Inventory reporting
* Pending reboot detection
* Root cause analysis documentation
* Operational SOPs and runbooks

---

## Environment Model

The lab is designed around a Microsoft infrastructure environment including:

* Windows Server 2019 / 2022
* Active Directory Domain Services
* DNS
* DHCP
* Hyper-V
* Domain-joined servers and endpoints
* PowerShell administration
* Remote server administration tools

---

## Repository Structure

```text
windows-server-operations-healthcheck-lab/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── Windows-Server-Operations-Case-Study.md
│   ├── Security-Health-Check-Framework.md
│   └── Root-Cause-Analysis-Example.md
│
├── scripts/
│   ├── Get-ServerHealthReport.ps1
│   ├── Get-ADHealthCheck.ps1
│   ├── Get-DNSDHCPStatus.ps1
│   ├── Get-PendingRebootStatus.ps1
│   ├── Get-LocalAdminAudit.ps1
│   └── Get-ServerInventoryReport.ps1
│
├── runbooks/
│   ├── Server-Health-Check-Runbook.md
│   ├── Vulnerability-Remediation-Runbook.md
│   ├── AD-DNS-DHCP-Troubleshooting-SOP.md
│   └── Remote-Datacenter-Administration-SOP.md
│
├── reports/
│   └── sample-server-health-report.csv
│
└── diagrams/
    └── server-operations-workflow.png
```

---

## Core Case Study

### Windows Server Operations and Security Health Check Framework

This case study demonstrates how a Server Engineer can create operational visibility across Windows infrastructure using a combination of PowerShell, documentation and governance controls.

The framework focuses on identifying server health risks, documenting non-compliant findings, performing remediation, and maintaining evidence for operational and security review.

---

## Operational Areas Covered

### 1. Server Health Reporting

Checks include:

* Server uptime
* Disk space usage
* Windows service status
* Event log indicators
* Pending reboots
* Operating system version
* Patch status indicators

### 2. Active Directory Health Checks

Checks include:

* Domain controller availability
* Replication status
* DNS registration
* SYSVOL and NETLOGON availability
* Basic AD service validation

### 3. DNS and DHCP Validation

Checks include:

* DNS service status
* Forward lookup validation
* Reverse lookup validation
* DHCP service status
* DHCP scope availability
* Lease usage visibility

### 4. Security Health Check Remediation

Focus areas include:

* Local administrator group auditing
* Non-compliant configuration findings
* Pending reboot remediation
* Vulnerability remediation tracking
* Documentation of corrective actions

### 5. Inventory Reporting

Inventory reporting includes:

* Server name
* Operating system
* IP address
* Domain role
* Last boot time
* Installed features
* Disk capacity
* Hyper-V role presence

---

## Sample PowerShell Use Cases

```powershell
# Get installed hotfixes
Get-HotFix

# Check pending reboot registry key
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending"

# Check critical services
Get-Service -Name DNS,DHCPServer,NTDS

# Export server information
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsHardwareAbstractionLayer
```

---

## Skills Demonstrated

* Windows Server Administration
* Active Directory Operations
* DNS and DHCP Support
* PowerShell Scripting
* Server Health Monitoring
* Security Remediation
* Infrastructure Documentation
* Root Cause Analysis
* Change and Compliance Awareness
* Hyper-V Operations

---

## Alignment to Senior Server Engineer Responsibilities

This project directly supports responsibilities such as:

* Managing and supporting server environments
* Supporting AD, DNS, DHCP and Windows services
* Executing compliance and remediation activities
* Maintaining operational documentation
* Supporting virtualized infrastructure
* Performing health checks and reporting
* Troubleshooting server and network issues
* Supporting change management and root cause analysis

---

## Future Enhancements

Planned improvements include:

* Automated HTML health reports
* Hyper-V host and VM reporting
* Event log error classification
* Security baseline comparison scripts
* Integration with vulnerability scan outputs
* Dashboard-style compliance reporting

---

## Author

**Michael Francis**
Infrastructure Engineering Portfolio Project
MGR Technologies
