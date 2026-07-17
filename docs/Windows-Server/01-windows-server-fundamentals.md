# Tutorial 01 — Windows Server Fundamentals

**Subtitle:** Roles, Features, Services, Storage, Networking, Remote Administration, and Basic Troubleshooting  
**Audience:** New Windows Server administrators, developers who support server-hosted applications, and technical staff preparing to work with Hyper-V and Windows Failover Clustering  
**Primary platform:** Windows Server 2022 or Windows Server 2025 with Desktop Experience  
**Lab style:** Safe, hands-on, and suitable for a disposable virtual machine  
**Estimated study time:** 6–10 hours  
**Estimated lab time:** 4–6 hours

---

## Table of Contents

1. [Learning Objectives](#1-learning-objectives)
2. [How to Use This Tutorial](#2-how-to-use-this-tutorial)
3. [Windows Server in an Enterprise Environment](#3-windows-server-in-an-enterprise-environment)
4. [Core Terminology](#4-core-terminology)
5. [Windows Server Installation Options and Editions](#5-windows-server-installation-options-and-editions)
6. [Administrative Interfaces and Tools](#6-administrative-interfaces-and-tools)
7. [Roles, Role Services, Features, Services, Applications, and Processes](#7-roles-role-services-features-services-applications-and-processes)
8. [Local and Remote Server Administration](#8-local-and-remote-server-administration)
9. [PowerShell Fundamentals for Administrators](#9-powershell-fundamentals-for-administrators)
10. [Storage and Capacity Fundamentals](#10-storage-and-capacity-fundamentals)
11. [Networking Fundamentals](#11-networking-fundamentals)
12. [Services, Processes, and Scheduled Tasks](#12-services-processes-and-scheduled-tasks)
13. [Event Logs and Basic Troubleshooting](#13-event-logs-and-basic-troubleshooting)
14. [Safe Operational Practices](#14-safe-operational-practices)
15. [Lab Environment Preparation](#15-lab-environment-preparation)
16. [Lab 1 — Build a Server Inventory](#16-lab-1--build-a-server-inventory)
17. [Lab 2 — Install and Remove a Windows Feature](#17-lab-2--install-and-remove-a-windows-feature)
18. [Lab 3 — Create and Manage a Test Service](#18-lab-3--create-and-manage-a-test-service)
19. [Lab 4 — Configure and Test PowerShell Remoting](#19-lab-4--configure-and-test-powershell-remoting)
20. [Lab 5 — Diagnose a Simulated Low-Disk-Space Incident](#20-lab-5--diagnose-a-simulated-low-disk-space-incident)
21. [Lab 6 — Troubleshoot an RDP Session Without Rebooting the Server](#21-lab-6--troubleshoot-an-rdp-session-without-rebooting-the-server)
22. [Lab 7 — Produce a Reusable Health-Check Report](#22-lab-7--produce-a-reusable-health-check-report)
23. [Capstone Exercise](#23-capstone-exercise)
24. [Command Reference](#24-command-reference)
25. [Review Questions](#25-review-questions)
26. [Recommended Next Steps](#26-recommended-next-steps)
27. [Official References](#27-official-references)

---

# 1. Learning Objectives

After completing this tutorial, you should be able to:

- Explain how Windows Server differs from a user workstation.
- Distinguish a **role**, **role service**, **feature**, **service**, **application**, and **process**.
- Use Server Manager, Computer Management, Task Manager, Services, Event Viewer, Disk Management, and PowerShell.
- Perform a basic server health assessment.
- Identify disk, memory, CPU, service, event-log, and networking problems.
- Connect to a server through Remote Desktop and PowerShell Remoting.
- Explain the difference between disconnecting and signing out of a remote session.
- Install and remove Windows roles or features safely.
- Create an inventory and operational baseline.
- Diagnose a low-disk-space incident without immediately rebooting the server.
- Apply a least-disruptive troubleshooting workflow.
- Recognize when an operation is read-only, low risk, service-affecting, high risk, or destructive.

This tutorial does **not** yet cover Hyper-V clustering, SAN administration, Cluster Shared Volumes, quorum, or failover. Those topics belong to later tutorials.

---

# 2. How to Use This Tutorial

Each technical action is assigned a risk label.

| Label | Meaning |
|---|---|
| **READ-ONLY** | Collects information and should not change system state. |
| **LOW RISK** | Changes a noncritical setting or lab component and is normally reversible. |
| **SERVICE IMPACT** | Can interrupt a service or connected users. |
| **HIGH RISK** | Can affect system availability, networking, storage, or authentication. |
| **DESTRUCTIVE** | Can delete data, break startup, or make recovery difficult. |

When working on a production server:

1. Begin with read-only commands.
2. Record the current state.
3. Identify recent changes.
4. Confirm backups or rollback options.
5. Apply the least disruptive correction.
6. Validate both the operating system and the hosted application.
7. Document what happened.

> **Production rule:** Do not copy commands from a tutorial into a production server unless you understand the target, scope, expected output, failure mode, and rollback path.

---

# 3. Windows Server in an Enterprise Environment

Windows Server is an operating system designed to host shared services and business workloads. A server may provide one or several functions:

```text
Windows Server
├── Web applications
├── Databases
├── File shares
├── Identity and authentication
├── DNS and DHCP
├── Virtual machines
├── Backup services
├── GIS services
└── Clustered workloads
```

A user workstation is usually optimized for interactive use by one person. A server is commonly optimized for:

- Continuous availability
- Remote administration
- Multiple users or applications
- Centralized security
- Automation
- Monitoring
- Controlled change
- Backup and recovery
- Predictable resource consumption

A production application often depends on several layers:

```text
Users
  ↓
DNS / Network / Firewall
  ↓
Web Server or Reverse Proxy
  ↓
Application Service
  ↓
Database or File Storage
  ↓
Windows Server
  ↓
Virtualization and Physical Infrastructure
```

A symptom at the application layer may originate much lower in the stack. For example:

```text
Login page fails
  ↓
Application cannot read configuration
  ↓
Database transaction fails
  ↓
Operating system cannot write temporary data
  ↓
System volume is full
```

This layered perspective is one of the most important habits in server administration.

---

# 4. Core Terminology

## 4.1 Host

A **host** is a computer that runs workloads or virtual machines. In Hyper-V, the physical Windows Server running the Hyper-V role is called a **Hyper-V host**（Hyper-V 主机）.

## 4.2 Guest

A **guest** is a virtual machine running inside a virtualization host. Its operating system is the **guest operating system**（来宾操作系统）.

## 4.3 Node

A **node**（节点） is a server participating in a cluster. A standalone Windows Server is not automatically a cluster node.

## 4.4 Role

A **server role**（服务器角色） is a major function provided by Windows Server.

Examples:

- Hyper-V
- Web Server (IIS)
- DNS Server
- DHCP Server
- Active Directory Domain Services
- Remote Desktop Services

## 4.5 Role Service

A **role service**（角色服务） is a component within a larger role.

For IIS, examples include:

- Web Server
- Management Tools
- HTTP Logging
- Windows Authentication

## 4.6 Feature

A **feature**（功能组件） supports or extends the operating system but is not necessarily the server’s primary purpose.

Examples:

- Failover Clustering
- .NET Framework features
- Windows Server Backup
- Telnet Client
- Multipath I/O

## 4.7 Service

A **Windows service**（Windows 服务） is a long-running background component managed by the Service Control Manager.

Examples:

- Windows Event Log
- Windows Update
- Print Spooler
- SQL Server
- Portal for ArcGIS

A service can often start before any user signs in.

## 4.8 Application

An **application** is installed software that provides business functionality. It may contain multiple services, processes, configuration files, databases, and web components.

Examples:

- ArcGIS Enterprise
- Microsoft SQL Server
- PostgreSQL
- IIS-hosted web applications
- Backup software

## 4.9 Process

A **process**（进程） is a currently running program instance.

Examples:

- `powershell.exe`
- `java.exe`
- `sqlservr.exe`
- `w3wp.exe`
- `explorer.exe`

One service may create one or more processes. A process may also be launched interactively by a user.

## 4.10 Session

A **session**（会话） represents a user’s logon environment. Remote Desktop creates a remote interactive session.

- **Disconnect:** The session remains logged on and applications keep running.
- **Sign out / log off:** The session ends and user-owned applications are closed.

## 4.11 Volume

A **volume**（卷） is a formatted storage area that Windows can mount with a drive letter such as `C:` or as a folder mount point.

## 4.12 Event Log

An **event log**（事件日志） is a structured record of operating-system, security, service, and application events.

---

# 5. Windows Server Installation Options and Editions

## 5.1 Desktop Experience

Desktop Experience includes the graphical Windows shell and common GUI management tools.

Best for:

- New administrators
- Applications requiring GUI interaction
- Environments where vendor tools require a desktop
- Lab learning

## 5.2 Server Core

Server Core is a minimal installation without the full desktop shell.

Advantages:

- Smaller attack surface
- Fewer installed components
- Reduced servicing footprint
- Lower resource consumption

Management methods include:

- PowerShell
- Windows Admin Center
- Server Manager from another computer
- MMC tools from another computer
- Remote Desktop command-line environment

For a first lab, Desktop Experience is easier. For future production design, Server Core should be evaluated when application support permits it.

## 5.3 Standard and Datacenter

At a high level:

- **Standard** is commonly used for physical or lightly virtualized environments.
- **Datacenter** includes broader virtualization and software-defined infrastructure rights and capabilities.

Licensing details change and should always be confirmed against the current Microsoft Product Terms and your organization’s licensing agreement.

---

# 6. Administrative Interfaces and Tools

## 6.1 Server Manager

**Server Manager** is a central GUI for managing one or more Windows Servers.

Common tasks:

- View local-server status
- Add or remove roles and features
- Manage a server pool
- Launch administrative tools
- Review service and event alerts
- Manage remote servers

Launch:

```powershell
ServerManager.exe
```

Server Manager is useful for discovery and orchestration, but it does not replace application-specific tools.

## 6.2 Computer Management

Launch:

```powershell
compmgmt.msc
```

It provides access to:

- Event Viewer
- Shared Folders
- Local Users and Groups
- Device Manager
- Disk Management
- Services and Applications

## 6.3 Task Manager

Launch:

```powershell
taskmgr.exe
```

Useful tabs:

- **Processes:** Current CPU, memory, disk, and network usage
- **Performance:** Resource trends and system totals
- **Users:** Active and disconnected sessions
- **Details:** Process IDs, usernames, and executable details
- **Services:** Service status linked to processes

Task Manager is excellent for immediate triage, but it does not provide a complete historical record.

## 6.4 Services

Launch:

```powershell
services.msc
```

You can inspect:

- Service name
- Display name
- Status
- Startup type
- Logon account
- Dependencies
- Recovery behavior

Do not change a production service account or startup type without understanding the vendor requirements.

## 6.5 Event Viewer

Launch:

```powershell
eventvwr.msc
```

Primary logs:

- Application
- Security
- Setup
- System
- Forwarded Events

Additional product logs are located under:

```text
Applications and Services Logs
```

## 6.6 Disk Management

Launch:

```powershell
diskmgmt.msc
```

Use it to inspect:

- Disks
- Partitions
- Volumes
- Drive letters
- File systems
- Unallocated space
- Offline disks

Do not initialize, format, or delete a disk until its ownership and purpose are known.

## 6.7 Windows Admin Center

Windows Admin Center is a browser-based management platform for Windows Servers and clusters. It can centralize server, storage, certificate, networking, update, Hyper-V, and cluster management.

Use organization-approved deployment and authentication practices. Do not expose it directly to the public internet.

## 6.8 PowerShell

PowerShell is both:

- An interactive administrative shell
- An automation and configuration language

PowerShell commands usually return structured objects rather than plain text. This enables reliable filtering, sorting, export, and automation.

---

# 7. Roles, Role Services, Features, Services, Applications, and Processes

The following example shows how these concepts relate:

```text
Windows Server
└── Role: Web Server (IIS)
    ├── Role Service: Web Server
    ├── Role Service: HTTP Logging
    ├── Role Service: Management Console
    └── Windows Services
        ├── World Wide Web Publishing Service
        └── Windows Process Activation Service
            └── Processes
                └── w3wp.exe
                    └── Hosted web application
```

Another example:

```text
Windows Server
└── Application: ArcGIS Enterprise Portal
    ├── Windows service
    ├── Java processes
    ├── Configuration
    ├── Internal data stores
    ├── Logs
    └── Web endpoints
```

## 7.1 Discover Installed Roles and Features

**READ-ONLY**

```powershell
Get-WindowsFeature
```

Show only installed components:

```powershell
Get-WindowsFeature |
    Where-Object InstallState -eq 'Installed'
```

Search for a component:

```powershell
Get-WindowsFeature |
    Where-Object Name -like '*Web*'
```

## 7.2 Install a Feature

**LOW RISK in a lab; potentially SERVICE IMPACT in production**

```powershell
Install-WindowsFeature -Name Telnet-Client
```

With management tools where supported:

```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
```

## 7.3 Remove a Feature

**LOW RISK in a lab; potentially HIGH RISK in production**

```powershell
Uninstall-WindowsFeature -Name Telnet-Client
```

Never remove a role simply because it appears unused. Confirm dependencies, ownership, and change approval.

---

# 8. Local and Remote Server Administration

## 8.1 Local Console

The local console is direct interaction with the server through:

- Physical keyboard and monitor
- Hypervisor console
- iDRAC, iLO, or similar out-of-band console
- Cloud serial or console access

Console access is valuable when RDP, networking, or authentication is failing.

## 8.2 Remote Desktop

Remote Desktop transmits the user interface from the server to an administrator’s client.

Launch:

```powershell
mstsc.exe
```

Administrative mode:

```powershell
mstsc.exe /admin
```

The `/admin` switch is useful for administrative access, particularly in Remote Desktop Services environments. It does not magically repair a broken server and may behave similarly to a regular administrative RDP connection on systems without an RDS deployment.

## 8.3 Disconnect Versus Sign Out

### Disconnect

Closing the RDP window normally disconnects the session.

Effects:

- User remains logged on
- Programs continue running
- Session consumes resources
- A later reconnect may resume the session

### Sign out

Signing out ends the session.

Effects:

- User programs close
- Profile resources are released
- Unsaved work may be lost
- The operating system and server services continue running

## 8.4 Inspect Sessions

**READ-ONLY**

```powershell
quser
```

or:

```powershell
query user
```

Example output:

```text
USERNAME    SESSIONNAME     ID   STATE    IDLE TIME   LOGON TIME
admin       rdp-tcp#4       3    Active   .           7/14/2026 9:15 AM
operator                    5    Disc     1:22        7/14/2026 8:03 AM
```

## 8.5 Log Off a Specific Session

**SERVICE IMPACT to that user session**

```powershell
logoff 5
```

This logs off session ID `5`. Verify the correct session before running it.

## 8.6 PowerShell Remoting

PowerShell Remoting commonly uses WinRM and WS-Management on Windows.

Enable receiving remote commands:

**HIGH RISK if firewall, authentication, or network scope is not understood**

```powershell
Enable-PSRemoting -Force
```

Interactive remote session:

```powershell
Enter-PSSession -ComputerName LAB-SRV01 -Credential LAB\AdminUser
```

Exit:

```powershell
Exit-PSSession
```

One-time command:

```powershell
Invoke-Command -ComputerName LAB-SRV01 -ScriptBlock {
    Get-Volume
}
```

In a domain environment, Kerberos is normally preferred. Workgroup remoting requires additional security considerations; do not broadly configure TrustedHosts without understanding the consequences.

---

# 9. PowerShell Fundamentals for Administrators

## 9.1 Cmdlet Naming

PowerShell uses the pattern:

```text
Verb-Noun
```

Examples:

```powershell
Get-Service
Start-Service
Stop-Service
Restart-Service
Get-Process
Get-Volume
Get-WinEvent
```

## 9.2 Discovery

Find commands:

```powershell
Get-Command *service*
```

Read help:

```powershell
Get-Help Get-Service
Get-Help Get-Service -Examples
Get-Help Get-Service -Full
```

Update help content when permitted:

```powershell
Update-Help
```

## 9.3 Objects and the Pipeline

This command returns service objects:

```powershell
Get-Service
```

Filter running services:

```powershell
Get-Service |
    Where-Object Status -eq 'Running'
```

Sort by display name:

```powershell
Get-Service |
    Sort-Object DisplayName
```

Select properties:

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status
```

Export:

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status |
    Export-Csv C:\Lab\services.csv -NoTypeInformation
```

## 9.4 Variables

```powershell
$serverName = $env:COMPUTERNAME
$systemDrive = Get-Volume -DriveLetter C
```

## 9.5 Error Handling

```powershell
try {
    Get-Service -Name 'NonexistentService' -ErrorAction Stop
}
catch {
    Write-Warning "The service could not be read: $($_.Exception.Message)"
}
```

## 9.6 Administrative Context

Check current identity:

```powershell
whoami
```

Check whether PowerShell is elevated:

```powershell
$principal = New-Object Security.Principal.WindowsPrincipal(
    [Security.Principal.WindowsIdentity]::GetCurrent()
)

$principal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)
```

An account may belong to Administrators but still run a non-elevated shell due to User Account Control.

---

# 10. Storage and Capacity Fundamentals

A complete storage model will be covered in Tutorial 02. For now, understand this basic chain:

```text
Disk
  ↓
Partition
  ↓
Volume
  ↓
File system
  ↓
Drive letter or mount point
  ↓
Folders and application data
```

In a virtual environment:

```text
Physical or shared storage
  ↓
Virtual disk file
  ↓
Guest disk
  ↓
Partition
  ↓
Guest volume such as C:
```

## 10.1 Read Storage Information

**READ-ONLY**

```powershell
Get-Disk
Get-Partition
Get-Volume
Get-PSDrive -PSProvider FileSystem
```

A useful capacity view:

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object DriveLetter,
                  FileSystemLabel,
                  FileSystem,
                  HealthStatus,
                  SizeRemaining,
                  Size
```

Human-readable values:

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object DriveLetter,
        @{Name='FreeGB'; Expression={
            [math]::Round($_.SizeRemaining / 1GB, 2)
        }},
        @{Name='SizeGB'; Expression={
            [math]::Round($_.Size / 1GB, 2)
        }},
        @{Name='FreePercent'; Expression={
            if ($_.Size -gt 0) {
                [math]::Round(($_.SizeRemaining / $_.Size) * 100, 1)
            }
        }},
        HealthStatus
```

## 10.2 Why Low Disk Space Is Serious

A full system volume can affect:

- Event logging
- Temporary files
- User profiles
- RDP sessions
- Windows servicing
- Application logs
- Database transactions
- Search indexes
- Page file growth
- Crash dumps
- Software updates

A service may still appear “Running” while its operations fail because it cannot write data.

## 10.3 Suggested Alert Logic

Thresholds depend on workload, but a baseline might be:

| State | Example Rule |
|---|---|
| Warning | Less than 20% free |
| Critical | Less than 10% free |
| Emergency | Less than 5 GB free |
| Growth risk | Projected to fill before next maintenance window |

Percentage alone is insufficient. Ten percent of a 10 TB volume is 1 TB, while ten percent of a 20 GB volume is only 2 GB.

---

# 11. Networking Fundamentals

A server depends on correct addressing, routing, name resolution, firewall rules, and service availability.

## 11.1 Inspect Interfaces and IP Configuration

**READ-ONLY**

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-NetIPAddress
Get-DnsClientServerAddress
Get-NetRoute
```

## 11.2 Basic Tests

Test name resolution:

```powershell
Resolve-DnsName LAB-SRV01
```

Test basic reachability:

```powershell
Test-Connection LAB-SRV01 -Count 2
```

Test a TCP port:

```powershell
Test-NetConnection LAB-SRV01 -Port 3389
```

Test HTTPS:

```powershell
Test-NetConnection portal.example.local -Port 443
```

## 11.3 Important Distinctions

A successful ping does not prove that:

- RDP is available
- HTTPS is available
- DNS is correct for all clients
- The application is healthy
- Authentication works
- The firewall permits the required port

Similarly, a failed ping does not always mean the server is down; ICMP may be blocked.

## 11.4 Do Not Change Production Network Settings Casually

Changing these settings remotely can disconnect you immediately:

- Static IP address
- Subnet mask
- Default gateway
- DNS servers
- VLAN
- NIC state
- Firewall profile
- Routing table

Network changes are **HIGH RISK** and should have console access and rollback planning.

---

# 12. Services, Processes, and Scheduled Tasks

## 12.1 Inspect Services

**READ-ONLY**

```powershell
Get-Service
```

Find stopped automatic services:

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.StartMode -eq 'Auto' -and
        $_.State -ne 'Running'
    } |
    Select-Object Name, DisplayName, State, StartMode, StartName
```

Inspect one service:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name,
                  DisplayName,
                  State,
                  StartMode,
                  StartName,
                  PathName
```

## 12.2 Service Dependencies

```powershell
Get-Service -Name Spooler -DependentServices
Get-Service -Name Spooler -RequiredServices
```

## 12.3 Start, Stop, and Restart

**SERVICE IMPACT**

```powershell
Start-Service -Name Spooler
Stop-Service -Name Spooler
Restart-Service -Name Spooler
```

Before restarting a production service, determine:

- Who uses it?
- Is it part of a cluster?
- Does the application require a specific shutdown sequence?
- Is a maintenance window required?
- Is a dependent database available?
- Is there active processing?
- Where are the logs?
- How will recovery be validated?

## 12.4 Processes

Top CPU consumers:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU, WorkingSet64
```

Top memory consumers:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name,
        Id,
        @{Name='MemoryMB'; Expression={
            [math]::Round($_.WorkingSet64 / 1MB, 1)
        }}
```

CPU values from `Get-Process` are cumulative processor time, not an instantaneous percentage.

## 12.5 Scheduled Tasks

Inspect:

```powershell
Get-ScheduledTask
```

Find non-ready tasks:

```powershell
Get-ScheduledTask |
    Where-Object State -ne 'Ready'
```

View recent result details:

```powershell
Get-ScheduledTask |
    Get-ScheduledTaskInfo |
    Select-Object TaskName, LastRunTime, LastTaskResult, NextRunTime
```

Be cautious: backup, cleanup, synchronization, certificate renewal, and maintenance tasks may run under service accounts.

---

# 13. Event Logs and Basic Troubleshooting

## 13.1 Event Severity

Common levels:

- Critical
- Error
- Warning
- Information
- Verbose

An error event is evidence, not automatically the root cause. Some systems generate expected or transient warnings.

## 13.2 Read Recent System Errors

**READ-ONLY**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Level     = 2
    StartTime = (Get-Date).AddHours(-4)
} |
    Select-Object TimeCreated, ProviderName, Id, Message
```

Level values commonly include:

```text
1 = Critical
2 = Error
3 = Warning
4 = Information
5 = Verbose
```

## 13.3 Read Recent Application Errors

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Application'
    Level     = 2
    StartTime = (Get-Date).AddHours(-4)
} |
    Select-Object TimeCreated, ProviderName, Id, Message
```

## 13.4 Search by Provider or Message

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    StartTime = (Get-Date).AddDays(-1)
} |
    Where-Object {
        $_.ProviderName -match 'disk|ntfs|service'
    } |
    Select-Object TimeCreated, ProviderName, Id, LevelDisplayName, Message
```

## 13.5 A Practical Troubleshooting Framework

Use this sequence:

```text
1. Define the symptom precisely.
2. Determine what still works.
3. Determine what fails.
4. Establish the time the failure began.
5. Identify recent changes.
6. Inspect resource pressure.
7. Inspect service state.
8. Inspect relevant event and application logs.
9. Test the lowest-risk hypothesis.
10. Validate recovery at every layer.
```

Example:

```text
Symptom: Portal login endpoint returns HTTP 500.
Still works: Base REST endpoint and organization metadata.
Fails: Sign-in settings endpoint.
System observation: C: has less than 1 GB free.
Likely mechanism: Application cannot complete database or temporary-file operations.
Low-risk correction: Safely restore capacity.
Validation: OS health, application endpoint, logs, user sign-in.
```

---

# 14. Safe Operational Practices

## 14.1 Separate Observation from Action

Observation:

```powershell
Get-Service
Get-Volume
Get-WinEvent
Get-NetIPConfiguration
```

Action:

```powershell
Restart-Service
Resize-Partition
Set-NetIPAddress
Remove-WindowsFeature
```

Do not mix data collection and remediation into one unreviewed script.

## 14.2 Record Before and After State

Before changing a service:

```powershell
Get-CimInstance Win32_Service -Filter "Name='ExampleService'" |
    Export-Clixml C:\Lab\ExampleService-before.xml
```

After:

```powershell
Get-CimInstance Win32_Service -Filter "Name='ExampleService'" |
    Export-Clixml C:\Lab\ExampleService-after.xml
```

## 14.3 Prefer Vendor-Supported Procedures

For complex applications:

- Use the product’s management console.
- Use documented service order.
- Respect clustered-resource ownership.
- Confirm supported backup and restore methods.
- Do not edit internal databases directly.

## 14.4 Do Not Reboot as the First Troubleshooting Step

A reboot may:

- Remove useful evidence
- Interrupt unrelated workloads
- Trigger failover
- Extend an outage
- Mask the root cause
- Create storage or database recovery work
- Fail to solve the underlying capacity problem

Reboot only when it is justified, approved, and validated as the least disruptive suitable action.

## 14.5 Do Not Delete Unknown Files

Particularly avoid manually deleting:

- Database files
- Transaction logs
- Virtual disks
- Checkpoint files
- Application indexes
- System component store files
- Files under vendor data directories
- Files currently opened by services

Move or archive files only when ownership and retention requirements are known.

---

# 15. Lab Environment Preparation

## 15.1 Recommended Lab Topology

Minimum:

```text
Your workstation
└── LAB-SRV01
    └── Windows Server 2022 or 2025 Desktop Experience
```

Enhanced:

```text
LAB-CLIENT01
└── Windows 11 administrative workstation

LAB-SRV01
└── Windows Server

Optional LAB-SRV02
└── Second Windows Server for remote-management practice
```

The servers may run in:

- Hyper-V
- VMware Workstation
- VMware ESXi
- VirtualBox
- A private cloud lab
- Another isolated virtualization platform

## 15.2 Suggested VM Resources

For a basic lab:

```text
2 virtual CPUs
4–8 GB RAM
80 GB virtual disk
1 virtual network adapter
```

## 15.3 Naming

Use nonproduction names:

```text
LAB-SRV01
LAB-SRV02
LAB-CLIENT01
```

## 15.4 Create the Lab Folder

Run elevated PowerShell:

```powershell
New-Item -Path C:\Lab -ItemType Directory -Force
New-Item -Path C:\Lab\Reports -ItemType Directory -Force
New-Item -Path C:\Lab\Logs -ItemType Directory -Force
New-Item -Path C:\Lab\Temp -ItemType Directory -Force
```

## 15.5 Capture a Baseline

```powershell
Get-ComputerInfo |
    Out-File C:\Lab\Reports\computer-info-baseline.txt

Get-WindowsFeature |
    Where-Object InstallState -eq 'Installed' |
    Export-Csv C:\Lab\Reports\installed-features-baseline.csv `
        -NoTypeInformation

Get-Service |
    Select-Object Name, DisplayName, Status, StartType |
    Export-Csv C:\Lab\Reports\services-baseline.csv `
        -NoTypeInformation

Get-Volume |
    Export-Csv C:\Lab\Reports\volumes-baseline.csv `
        -NoTypeInformation

Get-NetIPConfiguration |
    Format-List * |
    Out-File C:\Lab\Reports\network-baseline.txt
```

## 15.6 Optional Snapshot or Checkpoint

A lab checkpoint can help you reset between exercises.

However:

> A checkpoint is a lab convenience, not a production backup strategy.

Do not leave checkpoints indefinitely because differencing disks may grow and complicate storage.

---

# 16. Lab 1 — Build a Server Inventory

## Objective

Create a complete, read-only snapshot of a Windows Server.

## Risk

**READ-ONLY**

## Scenario

You have been asked to support an unfamiliar server. Before making changes, you must identify:

- Operating-system version
- Hostname and domain status
- Uptime
- Installed roles and features
- CPU and memory
- Disks and volumes
- Network configuration
- Running services
- Recent critical events

## Step 1 — Confirm Identity

```powershell
hostname
whoami
$env:COMPUTERNAME
```

Expected result:

- The hostname should match the lab server.
- The account should be the account you expect.
- If using a local account, output may resemble `LAB-SRV01\Administrator`.
- If domain joined, output may resemble `LAB\AdminUser`.

## Step 2 — Record Operating-System Information

```powershell
Get-ComputerInfo |
    Select-Object WindowsProductName,
                  WindowsVersion,
                  OsBuildNumber,
                  OsArchitecture,
                  CsName,
                  CsDomain,
                  CsDomainRole,
                  CsTotalPhysicalMemory
```

Calculate memory:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,
        @{Name='MemoryGB'; Expression={
            [math]::Round($_.TotalPhysicalMemory / 1GB, 2)
        }},
        Domain,
        PartOfDomain
```

## Step 3 — Calculate Uptime

```powershell
$os = Get-CimInstance Win32_OperatingSystem

[PSCustomObject]@{
    ComputerName = $env:COMPUTERNAME
    LastBootTime = $os.LastBootUpTime
    Uptime       = (Get-Date) - $os.LastBootUpTime
}
```

Interpretation:

- Very short uptime may indicate recent patching, failure, or maintenance.
- Long uptime is not automatically good; pending patches or stale state may exist.
- Investigate unexpected reboot times in Event Viewer.

## Step 4 — Inventory Installed Features

```powershell
Get-WindowsFeature |
    Where-Object InstallState -eq 'Installed' |
    Select-Object DisplayName, Name, FeatureType |
    Sort-Object DisplayName
```

Export:

```powershell
Get-WindowsFeature |
    Where-Object InstallState -eq 'Installed' |
    Select-Object DisplayName, Name, FeatureType |
    Export-Csv C:\Lab\Reports\installed-components.csv `
        -NoTypeInformation
```

## Step 5 — Inventory Storage

```powershell
Get-Disk |
    Select-Object Number,
                  FriendlyName,
                  PartitionStyle,
                  OperationalStatus,
                  HealthStatus,
                  Size
```

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object DriveLetter,
                  FileSystemLabel,
                  FileSystem,
                  HealthStatus,
        @{Name='SizeGB'; Expression={
            [math]::Round($_.Size / 1GB, 2)
        }},
        @{Name='FreeGB'; Expression={
            [math]::Round($_.SizeRemaining / 1GB, 2)
        }},
        @{Name='FreePercent'; Expression={
            if ($_.Size -gt 0) {
                [math]::Round(($_.SizeRemaining / $_.Size) * 100, 1)
            }
        }}
```

Questions:

1. Which volume is the system volume?
2. Which volume has the least free capacity?
3. Are all volumes healthy?
4. Is any volume missing a label?
5. Is there unallocated space?

## Step 6 — Inventory Networking

```powershell
Get-NetAdapter |
    Select-Object Name,
                  InterfaceDescription,
                  Status,
                  LinkSpeed,
                  MacAddress
```

```powershell
Get-NetIPConfiguration
```

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

Questions:

1. Is the server using DHCP or static addressing?
2. What is the default gateway?
3. Which DNS servers are configured?
4. Are there disabled or disconnected adapters?
5. Is more than one default gateway present?

## Step 7 — Inventory Services

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name,
                  DisplayName,
                  State,
                  StartMode,
                  StartName |
    Export-Csv C:\Lab\Reports\service-inventory.csv `
        -NoTypeInformation
```

Find automatic services that are stopped:

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.StartMode -eq 'Auto' -and
        $_.State -ne 'Running'
    } |
    Select-Object Name, DisplayName, State, StartMode, StartName
```

Do not assume every stopped automatic service is broken. Some services use trigger-start behavior.

## Step 8 — Check Recent Critical and Error Events

```powershell
$start = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    StartTime = $start
} |
    Where-Object Level -in 1, 2 |
    Select-Object TimeCreated,
                  ProviderName,
                  Id,
                  LevelDisplayName,
                  Message |
    Export-Csv C:\Lab\Reports\system-errors-24h.csv `
        -NoTypeInformation
```

Repeat for Application:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Application'
    StartTime = $start
} |
    Where-Object Level -in 1, 2 |
    Select-Object TimeCreated,
                  ProviderName,
                  Id,
                  LevelDisplayName,
                  Message |
    Export-Csv C:\Lab\Reports\application-errors-24h.csv `
        -NoTypeInformation
```

## Step 9 — Write a Short Assessment

Create:

```text
C:\Lab\Reports\initial-assessment.txt
```

Use this template:

```text
Server:
Date:
Administrator:
OS:
Uptime:
Domain membership:
Primary function:
CPU/RAM:
System volume:
Other volumes:
Network summary:
Installed roles/features of interest:
Stopped automatic services:
Important recent events:
Immediate risks:
Recommended next read-only checks:
```

## Validation

Confirm that the Reports folder contains:

```powershell
Get-ChildItem C:\Lab\Reports
```

## What You Learned

You built a baseline without changing the server. This is the correct starting point for nearly every unfamiliar production system.

---

# 17. Lab 2 — Install and Remove a Windows Feature

## Objective

Use both Server Manager and PowerShell to manage Windows features.

## Risk

**LOW RISK in this isolated lab**

## Part A — GUI Installation

1. Open **Server Manager**.
2. Select **Manage**.
3. Select **Add Roles and Features**.
4. Choose **Role-based or feature-based installation**.
5. Select `LAB-SRV01`.
6. On the **Features** page, select **Telnet Client**.
7. Complete the wizard.
8. Do not select automatic restart.

Validate:

```powershell
Get-WindowsFeature Telnet-Client
```

Expected:

```text
Install State: Installed
```

Test:

```powershell
telnet
```

Exit Telnet:

```text
quit
```

## Part B — PowerShell Removal

```powershell
Uninstall-WindowsFeature -Name Telnet-Client
```

Validate:

```powershell
Get-WindowsFeature Telnet-Client
```

## Part C — Reinstall with PowerShell

```powershell
Install-WindowsFeature -Name Telnet-Client
```

## Part D — Export Change Evidence

```powershell
Get-WindowsFeature Telnet-Client |
    Format-List * |
    Out-File C:\Lab\Reports\telnet-feature-state.txt
```

## Cleanup

```powershell
Uninstall-WindowsFeature -Name Telnet-Client
```

## Questions

1. What changed in Server Manager?
2. Was a reboot required?
3. What is the difference between `Display Name` and `Name`?
4. Why should a role removal receive more scrutiny than this lab feature?
5. How would you determine whether a production application depends on a feature?

---

# 18. Lab 3 — Create and Manage a Test Service

## Objective

Understand the relationship between services, processes, startup type, service accounts, and event logs.

## Risk

**LOW RISK because the service is lab-only**

## Design

You will create a PowerShell script that writes a timestamp to a log. A scheduled task is a more natural mechanism for periodic scripts, but this lab uses a simple Windows service wrapper pattern only to teach service inspection.

To avoid installing external service wrappers, create a service that launches a harmless long-running PowerShell loop.

## Step 1 — Create the Script

Create:

```text
C:\Lab\LabHeartbeat.ps1
```

Content:

```powershell
$logPath = 'C:\Lab\Logs\LabHeartbeat.log'

while ($true) {
    "$(Get-Date -Format o) - LAB heartbeat" |
        Out-File -FilePath $logPath -Append -Encoding utf8

    Start-Sleep -Seconds 10
}
```

## Step 2 — Create the Service

Open elevated PowerShell:

```powershell
$serviceName = 'LabHeartbeat'
$displayName = 'Lab Heartbeat Service'
$scriptPath  = 'C:\Lab\LabHeartbeat.ps1'

$binaryPath = (
    'powershell.exe -NoProfile -ExecutionPolicy Bypass ' +
    '-File "' + $scriptPath + '"'
)

New-Service `
    -Name $serviceName `
    -BinaryPathName $binaryPath `
    -DisplayName $displayName `
    -Description 'A disposable service used for Windows Server training.' `
    -StartupType Manual
```

## Step 3 — Inspect the Service

```powershell
Get-Service -Name LabHeartbeat
```

```powershell
Get-CimInstance Win32_Service -Filter "Name='LabHeartbeat'" |
    Format-List Name,
                DisplayName,
                State,
                StartMode,
                StartName,
                PathName,
                ProcessId
```

## Step 4 — Start the Service

```powershell
Start-Service -Name LabHeartbeat
```

Wait 30 seconds:

```powershell
Start-Sleep -Seconds 30
```

Read the log:

```powershell
Get-Content C:\Lab\Logs\LabHeartbeat.log -Tail 10
```

## Step 5 — Identify Its Process

```powershell
$svc = Get-CimInstance Win32_Service -Filter "Name='LabHeartbeat'"

Get-Process -Id $svc.ProcessId
```

Observe:

- Service name is not the same as process name.
- The service launches `powershell.exe`.
- Process ID changes after a restart.

## Step 6 — Change Startup Type

```powershell
Set-Service -Name LabHeartbeat -StartupType Automatic
```

Validate:

```powershell
Get-CimInstance Win32_Service -Filter "Name='LabHeartbeat'" |
    Select-Object Name, StartMode, State
```

## Step 7 — Stop and Restart

```powershell
Stop-Service -Name LabHeartbeat
Start-Sleep -Seconds 3
Start-Service -Name LabHeartbeat
```

Check whether the log resumes.

## Step 8 — Test Failure Evidence

Stop the service:

```powershell
Stop-Service -Name LabHeartbeat
```

Try to query its state:

```powershell
Get-Service -Name LabHeartbeat
```

This is a controlled failure, not necessarily an event-log error.

## Step 9 — Remove the Service

```powershell
Stop-Service -Name LabHeartbeat -ErrorAction SilentlyContinue

sc.exe delete LabHeartbeat
```

Confirm removal:

```powershell
Get-Service -Name LabHeartbeat -ErrorAction SilentlyContinue
```

Delete the script and log:

```powershell
Remove-Item C:\Lab\LabHeartbeat.ps1 -Force
Remove-Item C:\Lab\Logs\LabHeartbeat.log -Force `
    -ErrorAction SilentlyContinue
```

## Important Production Lesson

Do not create production services with `ExecutionPolicy Bypass` or run arbitrary scripts under powerful accounts. A real service should use:

- Signed and reviewed code
- Appropriate service identity
- Least privilege
- Controlled executable paths
- Logging
- Recovery policy
- Deployment records
- Monitoring

---

# 19. Lab 4 — Configure and Test PowerShell Remoting

## Objective

Administer a lab server remotely without relying on the graphical desktop.

## Risk

**LOW RISK in a private lab; HIGH RISK on an untrusted network**

## Requirements

Preferred:

- `LAB-CLIENT01`
- `LAB-SRV01`
- Both in the same Active Directory domain

Alternative:

- Use two lab servers in a private isolated network.
- Workgroup configuration requires additional authentication planning.

## Step 1 — Check WinRM

On `LAB-SRV01`:

```powershell
Get-Service WinRM
```

## Step 2 — Enable Remoting

On `LAB-SRV01`, elevated:

```powershell
Enable-PSRemoting -Force
```

Record listener configuration:

```powershell
winrm enumerate winrm/config/listener
```

## Step 3 — Test from Client

On `LAB-CLIENT01`:

```powershell
Test-WSMan LAB-SRV01
```

If DNS does not resolve, fix lab DNS or use the server’s correct name. Avoid weakening authentication simply to bypass name-resolution problems.

## Step 4 — Interactive Session

```powershell
Enter-PSSession -ComputerName LAB-SRV01 `
    -Credential LAB\AdminUser
```

Inside the session:

```powershell
hostname
whoami
Get-Volume
Get-Service WinRM
```

Exit:

```powershell
Exit-PSSession
```

## Step 5 — One-to-One Command

```powershell
Invoke-Command -ComputerName LAB-SRV01 -ScriptBlock {
    [PSCustomObject]@{
        ComputerName = $env:COMPUTERNAME
        User         = (whoami)
        Time         = Get-Date
        Uptime       = (Get-Date) -
            (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
    }
}
```

## Step 6 — Persistent Session

```powershell
$session = New-PSSession -ComputerName LAB-SRV01 `
    -Credential LAB\AdminUser
```

Run multiple commands:

```powershell
Invoke-Command -Session $session -ScriptBlock {
    Get-Volume
}

Invoke-Command -Session $session -ScriptBlock {
    Get-Service |
        Where-Object Status -eq 'Stopped' |
        Select-Object -First 10
}
```

Remove session:

```powershell
Remove-PSSession $session
```

## Step 7 — Copy a File Through the Session

```powershell
$session = New-PSSession -ComputerName LAB-SRV01 `
    -Credential LAB\AdminUser

Copy-Item C:\Lab\ClientNote.txt `
    -Destination C:\Lab\ClientNote.txt `
    -ToSession $session

Remove-PSSession $session
```

## Troubleshooting Checklist

```powershell
Resolve-DnsName LAB-SRV01
Test-NetConnection LAB-SRV01 -Port 5985
Test-WSMan LAB-SRV01
Get-Service WinRM
Get-NetFirewallRule -DisplayGroup 'Windows Remote Management'
```

## Security Discussion

Do not:

- Enable WinRM on public networks without controls.
- Use wildcard TrustedHosts casually.
- Embed administrator passwords in scripts.
- Disable certificate or authentication validation as a shortcut.
- Expose WinRM directly to the public internet.
- Use broad domain administrator rights for routine tasks.

---

# 20. Lab 5 — Diagnose a Simulated Low-Disk-Space Incident

## Objective

Practice detecting disk pressure, identifying large files, safely freeing lab capacity, and validating recovery.

## Risk

**LOW RISK in the lab if you follow the paths exactly**

## Important Safety Constraint

Do **not** fill the real system volume to a dangerous level. This lab creates a small temporary virtual hard disk mounted as `L:` and fills only that disposable volume.

## Step 1 — Create a Lab VHDX

Elevated PowerShell:

```powershell
$vhdPath = 'C:\Lab\LowSpaceLab.vhdx'

New-VHD -Path $vhdPath `
    -Dynamic `
    -SizeBytes 2GB
```

If `New-VHD` is unavailable, install Hyper-V management tools in the lab or perform this exercise on a disposable secondary virtual disk.

## Step 2 — Mount and Initialize

```powershell
Mount-VHD -Path $vhdPath
```

Find the new RAW disk:

```powershell
$disk = Get-Disk |
    Where-Object PartitionStyle -eq 'RAW' |
    Sort-Object Number -Descending |
    Select-Object -First 1
```

Verify carefully:

```powershell
$disk
```

Initialize only the lab disk:

```powershell
Initialize-Disk -Number $disk.Number -PartitionStyle GPT
```

Create and format:

```powershell
New-Partition `
    -DiskNumber $disk.Number `
    -UseMaximumSize `
    -DriveLetter L |
Format-Volume `
    -FileSystem NTFS `
    -NewFileSystemLabel 'LowSpaceLab' `
    -Confirm:$false
```

## Step 3 — Confirm Healthy Capacity

```powershell
Get-Volume -DriveLetter L |
    Select-Object DriveLetter,
        @{Name='FreeGB'; Expression={
            [math]::Round($_.SizeRemaining / 1GB, 2)
        }},
        @{Name='SizeGB'; Expression={
            [math]::Round($_.Size / 1GB, 2)
        }}
```

## Step 4 — Create Large Test Files

Use `fsutil` to create sparse-like allocated test files:

```powershell
New-Item L:\LabData -ItemType Directory -Force

fsutil file createnew L:\LabData\test1.bin 700000000
fsutil file createnew L:\LabData\test2.bin 700000000
fsutil file createnew L:\LabData\test3.bin 400000000
```

Check volume:

```powershell
Get-Volume -DriveLetter L |
    Select-Object DriveLetter,
        @{Name='FreeMB'; Expression={
            [math]::Round($_.SizeRemaining / 1MB, 0)
        }},
        @{Name='FreePercent'; Expression={
            [math]::Round(($_.SizeRemaining / $_.Size) * 100, 1)
        }}
```

## Step 5 — Diagnose the Largest Files

```powershell
Get-ChildItem L:\ -File -Recurse -Force |
    Sort-Object Length -Descending |
    Select-Object FullName,
        @{Name='SizeMB'; Expression={
            [math]::Round($_.Length / 1MB, 1)
        }}
```

Find directory size:

```powershell
Get-ChildItem L:\LabData -File -Recurse |
    Measure-Object Length -Sum |
    Select-Object Count,
        @{Name='TotalMB'; Expression={
            [math]::Round($_.Sum / 1MB, 1)
        }}
```

## Step 6 — Build an Alert

```powershell
$volume = Get-Volume -DriveLetter L

$freePercent = ($volume.SizeRemaining / $volume.Size) * 100

if ($volume.SizeRemaining -lt 500MB -or $freePercent -lt 10) {
    Write-Warning (
        "Volume L: is critically low. " +
        "Free: {0:N0} MB ({1:N1}%)." -f
        ($volume.SizeRemaining / 1MB),
        $freePercent
    )
}
elseif ($freePercent -lt 20) {
    Write-Warning (
        "Volume L: is below the warning threshold. " +
        "Free: {0:N1}%." -f $freePercent
    )
}
else {
    Write-Host "Volume L: has acceptable free space."
}
```

## Step 7 — Safely Recover Capacity

Confirm the files are lab-generated:

```powershell
Get-ChildItem L:\LabData
```

Remove only the lab files:

```powershell
Remove-Item L:\LabData\test3.bin -Force
```

Recheck:

```powershell
Get-Volume -DriveLetter L
```

Remove remaining lab data:

```powershell
Remove-Item L:\LabData -Recurse -Force
```

## Step 8 — Dismount and Remove the VHDX

```powershell
Dismount-VHD -Path $vhdPath
Remove-Item $vhdPath -Force
```

## Incident Report Exercise

Write:

```text
C:\Lab\Reports\low-space-incident.md
```

Include:

1. Symptom
2. Scope
3. Evidence
4. Largest consumers
5. Corrective action
6. Capacity before and after
7. Validation
8. Prevention
9. Why rebooting was unnecessary

## Production Lessons

When a real volume is full:

- Do not delete unknown files.
- Check application and retention requirements.
- Determine growth rate.
- Check whether the volume is virtual.
- Check whether the virtual disk can grow.
- Check underlying host, cluster, and storage capacity.
- Confirm whether logs can be archived.
- Establish monitoring and alerting.

---

# 21. Lab 6 — Troubleshoot an RDP Session Without Rebooting the Server

## Objective

Practice session management and least-disruptive recovery.

## Risk

**SERVICE IMPACT only to the selected lab session**

## Requirements

- Two administrative accounts or two RDP connections
- `LAB-SRV01`
- A disposable lab environment

## Step 1 — Open Two Sessions

Connect as:

```text
LAB\AdminA
LAB\AdminB
```

Keep both sessions open.

## Step 2 — Inspect Sessions

From `AdminB`:

```powershell
quser
```

Record:

- Username
- Session ID
- State
- Idle time

## Step 3 — Disconnect One Session

Close the `AdminA` RDP window without signing out.

From `AdminB`:

```powershell
quser
```

Observe that `AdminA` is now `Disc` but remains logged on.

## Step 4 — Reconnect

Reconnect as `AdminA`.

Observe whether the original desktop resumes.

## Step 5 — Simulate a Problematic User Shell

In `AdminA`, open Notepad and save all work first.

End only Explorer:

```powershell
Stop-Process -Name explorer -Force
```

The desktop and taskbar disappear. This is a user-shell problem, not a server failure.

Restart Explorer:

1. Press `Ctrl+Shift+Esc`.
2. In Task Manager, select **Run new task**.
3. Enter:

```text
explorer.exe
```

Alternative from a PowerShell window:

```powershell
Start-Process explorer.exe
```

## Step 6 — Log Off the Disconnected Session

Disconnect `AdminA` again.

From `AdminB`, run:

```powershell
quser
```

Identify the correct session ID.

Then:

```powershell
logoff <SessionID>
```

Example:

```powershell
logoff 4
```

Validate:

```powershell
quser
```

## Step 7 — Test Administrative RDP

From the client:

```powershell
mstsc.exe /admin
```

Connect to `LAB-SRV01`.

Document whether the behavior differs from a normal administrative RDP connection in your lab.

## Key Lessons

- A broken user desktop does not mean Windows Server is down.
- Ending Explorer affects the session shell, not background server services.
- Logging off one session is less disruptive than rebooting the server.
- A hypervisor or out-of-band console is valuable when RDP is unusable.
- Always identify the correct session ID before using `logoff`.

---

# 22. Lab 7 — Produce a Reusable Health-Check Report

## Objective

Create a safe PowerShell script that inventories a server and writes both human-readable and CSV reports.

## Risk

**READ-ONLY**

## Step 1 — Create the Script

Save as:

```text
C:\Lab\ServerHealthCheck.ps1
```

```powershell
[CmdletBinding()]
param(
    [string]$OutputDirectory = 'C:\Lab\Reports'
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

try {
    New-Item -Path $OutputDirectory `
        -ItemType Directory `
        -Force | Out-Null

    $timestamp = Get-Date -Format 'yyyyMMdd-HHmmss'
    $computer  = $env:COMPUTERNAME
    $baseName  = "$computer-$timestamp"

    $os = Get-CimInstance Win32_OperatingSystem
    $cs = Get-CimInstance Win32_ComputerSystem

    $summary = [PSCustomObject]@{
        ComputerName = $computer
        CollectedAt  = Get-Date
        OS           = $os.Caption
        OSVersion    = $os.Version
        BuildNumber  = $os.BuildNumber
        LastBootTime = $os.LastBootUpTime
        UptimeHours  = [math]::Round(
            ((Get-Date) - $os.LastBootUpTime).TotalHours,
            1
        )
        Domain       = $cs.Domain
        PartOfDomain = $cs.PartOfDomain
        MemoryGB     = [math]::Round(
            $cs.TotalPhysicalMemory / 1GB,
            2
        )
    }

    $volumes = Get-Volume |
        Where-Object DriveLetter |
        Select-Object DriveLetter,
                      FileSystemLabel,
                      FileSystem,
                      HealthStatus,
            @{Name='SizeGB'; Expression={
                [math]::Round($_.Size / 1GB, 2)
            }},
            @{Name='FreeGB'; Expression={
                [math]::Round($_.SizeRemaining / 1GB, 2)
            }},
            @{Name='FreePercent'; Expression={
                if ($_.Size -gt 0) {
                    [math]::Round(
                        ($_.SizeRemaining / $_.Size) * 100,
                        1
                    )
                }
            }}

    $automaticStopped = Get-CimInstance Win32_Service |
        Where-Object {
            $_.StartMode -eq 'Auto' -and
            $_.State -ne 'Running'
        } |
        Select-Object Name,
                      DisplayName,
                      State,
                      StartMode,
                      StartName

    $recentSystemErrors = Get-WinEvent -FilterHashtable @{
        LogName   = 'System'
        StartTime = (Get-Date).AddHours(-24)
    } -ErrorAction SilentlyContinue |
        Where-Object Level -in 1, 2 |
        Select-Object TimeCreated,
                      ProviderName,
                      Id,
                      LevelDisplayName,
                      Message

    $summary |
        Export-Csv (
            Join-Path $OutputDirectory "$baseName-summary.csv"
        ) -NoTypeInformation

    $volumes |
        Export-Csv (
            Join-Path $OutputDirectory "$baseName-volumes.csv"
        ) -NoTypeInformation

    $automaticStopped |
        Export-Csv (
            Join-Path $OutputDirectory "$baseName-stopped-services.csv"
        ) -NoTypeInformation

    $recentSystemErrors |
        Export-Csv (
            Join-Path $OutputDirectory "$baseName-system-errors.csv"
        ) -NoTypeInformation

    $reportPath = Join-Path `
        $OutputDirectory `
        "$baseName-report.txt"

    @"
WINDOWS SERVER HEALTH CHECK
===========================

Computer:       $computer
Collected:      $(Get-Date)
OS:             $($os.Caption)
Version:        $($os.Version)
Build:          $($os.BuildNumber)
Last boot:      $($os.LastBootUpTime)
Uptime hours:   $($summary.UptimeHours)
Domain:         $($cs.Domain)
Memory GB:      $($summary.MemoryGB)

VOLUME SUMMARY
--------------
$($volumes | Format-Table -AutoSize | Out-String)

STOPPED AUTOMATIC SERVICES
--------------------------
$($automaticStopped | Format-Table -AutoSize | Out-String)

RECENT SYSTEM ERRORS
--------------------
$($recentSystemErrors |
    Select-Object -First 20 |
    Format-Table -AutoSize |
    Out-String)
"@ | Out-File $reportPath -Encoding utf8

    Write-Host "Health check completed."
    Write-Host "Report: $reportPath"
}
catch {
    Write-Error (
        "Health check failed: {0}" -f
        $_.Exception.Message
    )

    exit 1
}
```

## Step 2 — Run the Script

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

C:\Lab\ServerHealthCheck.ps1
```

The process-scoped execution policy applies only to the current PowerShell process.

## Step 3 — Inspect Output

```powershell
Get-ChildItem C:\Lab\Reports |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 10
```

Open the text report:

```powershell
notepad (
    Get-ChildItem C:\Lab\Reports\*-report.txt |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1
).FullName
```

## Step 4 — Add Capacity Classification

Extend the `$volumes` expression with a state:

```powershell
@{Name='CapacityState'; Expression={
    $percent = if ($_.Size -gt 0) {
        ($_.SizeRemaining / $_.Size) * 100
    }
    else {
        0
    }

    if ($_.SizeRemaining -lt 5GB) {
        'Emergency'
    }
    elseif ($percent -lt 10) {
        'Critical'
    }
    elseif ($percent -lt 20) {
        'Warning'
    }
    else {
        'Healthy'
    }
}}
```

## Step 5 — Optional Multi-Server Extension

In a domain lab:

```powershell
$servers = 'LAB-SRV01', 'LAB-SRV02'

Invoke-Command -ComputerName $servers -ScriptBlock {
    Get-Volume |
        Where-Object DriveLetter |
        Select-Object PSComputerName,
                      DriveLetter,
                      Size,
                      SizeRemaining
}
```

## Production Improvements to Consider

- Code signing
- Centralized secure execution
- Structured logging
- Monitoring integration
- Credential-free Kerberos authentication
- Timeouts
- Retry policy
- HTML report
- Alert suppression
- Known-service allowlist
- Application-specific checks
- Cluster awareness
- Backup status
- Certificate expiration checks

---

# 23. Capstone Exercise

## Scenario

Users report that an internal web application intermittently fails. One administrator suggests rebooting the server immediately.

You must perform a read-only assessment and produce a recommendation.

## Required Evidence

Collect:

1. Server identity and uptime
2. CPU and memory status
3. Volume capacity
4. Network configuration
5. Relevant service states
6. Recent System and Application errors
7. Active and disconnected sessions
8. TCP test to the application port
9. A statement of what still works
10. A statement of what fails

## Suggested Commands

```powershell
hostname
whoami
Get-CimInstance Win32_OperatingSystem
Get-CimInstance Win32_ComputerSystem
Get-Volume
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10
Get-CimInstance Win32_Service
Get-NetIPConfiguration
Test-NetConnection localhost -Port 443
quser
Get-WinEvent
```

## Deliverable

Write an incident note using:

```text
Title:
Date and time:
Affected system:
Reported symptom:
Confirmed symptom:
Scope:
What still works:
Resource findings:
Service findings:
Network findings:
Log findings:
Most likely layer:
Immediate low-risk action:
Actions not recommended:
Validation plan:
Long-term prevention:
```

## Evaluation Criteria

Your answer should:

- Avoid unsupported conclusions.
- Separate evidence from inference.
- Avoid rebooting as the default.
- Choose a low-risk action first.
- Include a rollback or stop condition.
- Include application-level validation.

---

# 24. Command Reference

## System Identity

```powershell
hostname
whoami
Get-ComputerInfo
Get-CimInstance Win32_ComputerSystem
Get-CimInstance Win32_OperatingSystem
```

## Roles and Features

```powershell
Get-WindowsFeature
Install-WindowsFeature
Uninstall-WindowsFeature
```

## Services

```powershell
Get-Service
Start-Service
Stop-Service
Restart-Service
Set-Service
Get-CimInstance Win32_Service
```

## Processes

```powershell
Get-Process
Stop-Process
Start-Process
```

## Storage

```powershell
Get-Disk
Get-Partition
Get-Volume
Get-PSDrive
```

## Networking

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-NetIPAddress
Get-DnsClientServerAddress
Get-NetRoute
Resolve-DnsName
Test-Connection
Test-NetConnection
```

## Event Logs

```powershell
Get-WinEvent
eventvwr.msc
```

## Remote Administration

```powershell
mstsc.exe
mstsc.exe /admin
quser
logoff
Enable-PSRemoting
Test-WSMan
Enter-PSSession
Exit-PSSession
Invoke-Command
New-PSSession
Remove-PSSession
```

## Administrative Consoles

```powershell
ServerManager.exe
compmgmt.msc
services.msc
eventvwr.msc
diskmgmt.msc
taskmgr.exe
```

---

# 25. Review Questions

1. What is the difference between a Windows Server role and a feature?
2. What is the difference between a service and a process?
3. Why may a service show `Running` while the application still fails?
4. What is the difference between disconnecting and signing out of RDP?
5. Why is rebooting a poor first troubleshooting step?
6. What information should be collected before restarting a service?
7. Why does a successful ping not prove that an application is healthy?
8. What is the difference between free-space percentage and absolute free capacity?
9. Why should a server inventory be collected before making changes?
10. What does `Enable-PSRemoting` configure?
11. Why is broad TrustedHosts configuration risky?
12. Why should network changes have console access and rollback planning?
13. What is the purpose of `Get-WinEvent`?
14. What is the difference between an error event and a root cause?
15. Which commands in this tutorial are read-only?
16. Which actions can affect user sessions?
17. Why should application data not be deleted merely because it is large?
18. Why should a checkpoint not be treated as a backup?
19. How would you determine whether a stopped automatic service is actually abnormal?
20. What evidence would justify a server reboot?

---

# 26. Recommended Next Steps

After Tutorial 01, continue in this order:

1. **Tutorial 02 — Windows Server Storage Fundamentals**
   - Disks, partitions, volumes, VHDX, capacity, expansion, and safe cleanup

2. **Tutorial 03 — Hyper-V Fundamentals**
   - Hosts, guests, virtual switches, virtual disks, memory, and checkpoints

3. **Tutorial 04 — Enterprise Storage**
   - SAN, NAS, LUNs, Fibre Channel, iSCSI, and MPIO

4. **Tutorial 05 — Windows Failover Clustering**
   - Nodes, roles, resources, quorum, witness, and failover

5. **Tutorial 06 — Hyper-V Failover Cluster and CSV**
   - Clustered VMs, shared storage, Live Migration, and capacity layers

---

# 27. Official References

The following references are maintained by Microsoft and should be preferred over unofficial tutorials for production procedures.

- Server Manager  
  https://learn.microsoft.com/windows-server/administration/server-manager/server-manager

- Add or Remove Roles and Features  
  https://learn.microsoft.com/windows-server/administration/server-manager/add-remove-roles-features

- `Install-WindowsFeature`  
  https://learn.microsoft.com/powershell/module/servermanager/install-windowsfeature

- Manage Server Core  
  https://learn.microsoft.com/windows-server/administration/server-core/server-core-manage

- Roles, Role Services, and Features in Server Core  
  https://learn.microsoft.com/windows-server/administration/server-core/server-core-roles-and-services

- PowerShell Remoting  
  https://learn.microsoft.com/powershell/scripting/learn/ps101/08-powershell-remoting

- `Enable-PSRemoting`  
  https://learn.microsoft.com/powershell/module/microsoft.powershell.core/enable-psremoting

- `Enter-PSSession`  
  https://learn.microsoft.com/powershell/module/microsoft.powershell.core/enter-pssession

- PowerShell Remoting Security  
  https://learn.microsoft.com/powershell/scripting/security/remoting/winrm-security

- Remote Desktop Services Overview  
  https://learn.microsoft.com/windows-server/remote/remote-desktop-services/overview

- `mstsc` command reference  
  https://learn.microsoft.com/windows-server/administration/windows-commands/mstsc

- General RDP Troubleshooting  
  https://learn.microsoft.com/troubleshoot/windows-server/remote/rdp-error-general-troubleshooting

---

## Final Operational Principle

A Windows Server should be treated as a layered service platform, not merely as a remote desktop computer.

The safest administrator:

```text
observes first
→ identifies the affected layer
→ collects evidence
→ chooses the least disruptive action
→ validates recovery
→ documents the result
```
