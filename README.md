
<img width="1672" height="600" alt="linux-security-audit-banner png" src="https://github.com/user-attachments/assets/a2ab36a1-dbd5-4fba-84e1-25edbc3c70df" />

# Linux Security Baseline Audit & Hardening

<p align="center">
  <img src="./linux-security-audit-banner.png"
       alt="Linux Security Baseline Audit Banner"
       width="100%">
</p>

<p align="center">
  <strong>Linux Security Assessment | System Hardening | Security Verification</strong>
</p>

---

## Project Overview

The **Linux Security Baseline Audit** is a practical cybersecurity project focused on assessing and improving the security configuration of an Ubuntu Linux system.

The project involved reviewing Linux user accounts, permissions, running services, listening network ports, firewall configuration, system updates, and network security settings.

After completing the initial assessment, security improvements were implemented based on the identified configuration issues. A post-hardening assessment was then performed to verify the changes.

The project follows a before-and-after approach to demonstrate how Linux security configurations can be assessed, improved, and verified.

## Project Information

| Category | Details |
|---|---|
| Project Name | Linux Security Baseline Audit |
| Domain | Cybersecurity |
| Project Level | Beginner / Practical Implementation |
| Organization | Net Tech India |
| Operating System | Ubuntu 24.04.4 LTS |
| Virtualization | VMware Workstation |
| Application | Splunk Enterprise |
| Project Year | 2026 |

## Project Objectives

- Audit Linux user accounts, groups, and administrative privileges.
- Review file and directory permissions.
- Identify active services and running processes.
- Examine listening network ports.
- Review firewall rules and network security configurations.
- Check available system updates.
- Identify unnecessary services and security weaknesses.
- Apply appropriate Linux security hardening measures.
- Verify the system configuration after hardening.
- Document findings and maintain technical evidence.

## Lab Environment

The assessment was performed in an isolated Ubuntu virtual machine running through VMware Workstation.

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04.4 LTS |
| Architecture | x86-64 |
| Virtualization Platform | VMware Workstation |
| Shell | Bash |
| Primary User | adminn |
| Service Account | splunk |
| Security Application | Splunk Enterprise |
| Windows Host IP | 192.168.92.1 |
| Ubuntu VM IP | 192.168.92.129 |

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Ubuntu Linux | Operating system under assessment |
| VMware Workstation | Virtual machine environment |
| Linux Terminal | System administration and security checks |
| Bash | Command-line operations |
| APT | Package and system updates |
| UFW | Firewall configuration |
| systemctl | Service management |
| ps | Process inspection |
| ss | Listening port identification |
| sysctl | Kernel and network security settings |
| grep | Searching command output |
| awk | Filtering system information |
| Nmap | Network port verification |
| Splunk Enterprise | Application running in the lab environment |

## Assessment Scope

The project covered the following security areas:

1. **User and Group Management:** Reviewed local accounts, group memberships, and administrative privileges.
2. **File Permissions:** Inspected file ownership and permission configurations.
3. **Running Services:** Identified active services and unnecessary background services.
4. **Network Ports:** Examined listening ports and associated processes.
5. **Firewall Configuration:** Reviewed UFW status, rules, and traffic policies.
6. **Network Security:** Inspected IPv4 forwarding and ICMP redirect settings.
7. **System Updates:** Checked available package updates and installed updates.
8. **SSH Configuration:** Checked whether an SSH server was installed and running.
9. **Splunk Security:** Reviewed service execution, process ownership, and network access.

**Scope limitation:** This project focused on one Ubuntu virtual machine. It was not a full penetration test or an enterprise-wide security assessment.

## Assessment Methodology

The project was completed in six stages:

| Stage | Activity |
|---|---|
| 1 | Lab preparation |
| 2 | Initial security assessment |
| 3 | Documentation of findings |
| 4 | Security hardening |
| 5 | Post-hardening verification |
| 6 | Final reporting |

## Initial Security Assessment

The initial assessment identified configurations that required security improvements.

Key observations included:

- UFW firewall was inactive.
- Splunk processes were initially running under root.
- Splunk Web access was not restricted through UFW.
- An unrestricted inbound firewall rule existed for port 9997.
- CUPS, cups-browsed, Avahi, and ModemManager services were active.
- Selected IPv4 ICMP redirect settings were enabled.
- Available Ubuntu package updates required installation.

These observations were reviewed before applying security changes.

## Security Hardening Activities

The following improvements were implemented:

### 1. Firewall Hardening

- Enabled UFW.
- Configured the default incoming policy to deny.
- Allowed Splunk Web access only from the trusted Windows host.
- Removed the unrestricted inbound rule for port 9997.

### 2. Splunk Service Hardening

- Migrated Splunk from root execution to a dedicated `splunk` service account.
- Configured Splunk to run through systemd.
- Configured automatic service startup.
- Changed the `splunk` account login shell to `/usr/sbin/nologin`.
- Verified Splunk process ownership.

### 3. Unnecessary Service Management

Disabled services that were not required in the lab environment:

- CUPS
- cups-browsed
- Avahi
- ModemManager

### 4. Network Security Hardening

- Disabled IPv4 ICMP redirect acceptance.
- Disabled IPv4 ICMP redirect sending.
- Kept IPv4 packet forwarding disabled.

### 5. System Maintenance

- Installed available Ubuntu package updates.
- Booted into the updated kernel.
- Disabled the unused CD-ROM package repository entry.

## Before and After Comparison

| Security Area | Initial Assessment | After Hardening |
|---|---|---|
| Splunk Process Ownership | Running as root | Dedicated `splunk` account |
| Splunk Service | Startup configuration required improvement | Configured through systemd |
| Splunk Login Shell | Interactive shell | `/usr/sbin/nologin` |
| UFW Firewall | Inactive | Active |
| Incoming Traffic | No active UFW restriction | Default deny |
| Splunk Web Access | No UFW restriction | Restricted to trusted host |
| Port 9997 Rule | Unrestricted allow rule | Rule removed |
| CUPS Services | Active | Disabled |
| Avahi | Active | Disabled |
| ModemManager | Active | Disabled |
| ICMP Redirects | Selected settings enabled | Disabled |
| System Updates | Updates available | Available updates installed |

## Post-Hardening Verification

After implementing the security improvements, relevant checks were repeated.

The following results were verified:

- Splunk service was active through systemd.
- Splunk processes were running under the dedicated service account.
- The Splunk account had no sudo privileges.
- The account login shell was changed to `/usr/sbin/nologin`.
- UFW was active with default incoming traffic denied.
- Splunk Web access was restricted to the trusted Windows host.
- Selected unnecessary services were disabled.
- IPv4 ICMP redirect settings were disabled.
- The updated Ubuntu kernel was running.

### Nmap Network Verification

A TCP connection scan was performed from the Windows host to verify network access to selected ports on the Ubuntu virtual machine.

**Command:**

```bash
nmap -Pn -sT -p 8000,8089,9997,8191 192.168.92.129
```

**Observed Results:**

| Port | Service Description | Nmap Result |
|---|---|---|
| 8000/tcp | Splunk Web | Open |
| 8089/tcp | Splunk Management Port | Filtered |
| 8191/tcp | Splunk KV Store-related port | Filtered |
| 9997/tcp | Splunk Receiving Port | Filtered |

**Interpretation:**

- Port 8000 was accessible from the authorised Windows host.
- Ports 8089, 8191, and 9997 appeared filtered during the scan.
- The filtered result indicates that network filtering prevented Nmap from determining whether those ports were open or closed.
- It does not mean the associated services were stopped.

This verification demonstrated that the firewall was restricting access to selected ports from the tested host.

## Repository Structure

```text
Linux-Security-Baseline-Audit/
│
├── README.md
├── linux-security-audit-banner.png
│
├── Report/
│   ├── Linux Security Audit Report
│
└── Evidence/
    │
    ├── Initial-Assessment/
    │
    ├── Hardening/
    │   └── Hardening-Steps.md
    │
    └── After-Hardening/
        ├── E17_UFW_Firewall_After_Hardening
        ├── E18_Splunk_Systemd_Service_After_Hardening
        ├── E19_Splunk_process_ownership_after_hardening
        ├── E20_Splunk_web_services_after_hardening
        ├── E21_unnecessary_services_after_hardening
        ├── E22_modemManager_after_hardening
        └── E23_Linux_network_security_after_hardening
```

## Project Documentation & Evidence

- [View Technical Audit Report](Report/)
- [View Initial Assessment Evidence](Evidence/Initial-Assessment/)
- [View Hardening Documentation](Evidence/Hardening/)
- [View Post-Hardening Evidence](Evidence/After-Hardening/)

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Linux system security assessment.
- User and group management.
- Linux file permissions and ownership.
- Managing services using systemd.
- Running applications under dedicated service accounts.
- Configuring UFW firewall rules.
- Inspecting listening ports and running processes.
- Reviewing Linux kernel network security settings.
- Performing network port verification using Nmap.
- Applying security hardening techniques.
- Documenting technical findings and verification results.

## Limitations

- The assessment was limited to a single Ubuntu virtual machine.
- No enterprise-wide infrastructure was assessed.
- No full penetration test was performed.
- SSH server hardening was not performed because the SSH server was not installed.
- Splunk was used as an application in the lab; this project did not involve building a production SOC monitoring environment.

## Conclusion

The Linux Security Baseline Audit provided practical experience in identifying Linux security configuration issues, applying appropriate hardening measures, and verifying the resulting changes.

The project improved the security configuration of the Ubuntu virtual machine through firewall restrictions, service account hardening, unnecessary service management, network security configuration, and system updates.

It also strengthened my understanding of Linux administration, system security, and technical documentation.

---

**Project Domain:** Cybersecurity  
**Organization:** Net Tech India  
**Prepared by:** Awais Khan
