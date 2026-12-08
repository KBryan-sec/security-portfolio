# Security Portfolio

I'm Karon Bryan. I'm working toward a security analyst role. This repo is my hands-on lab work, and each lab is documented with what I did, what broke, and what I learned. Everything here was done by me in my own lab. I'm new to security and still learning, so I write down the mistakes too.

There are three tracks here. The blue team track is about watching the network, reading logs, and catching attacks. The IAM track is about who gets access to what, and proving it. The IT support track is the day-to-day help desk work: tickets, Group Policy, remote support, and troubleshooting. All three mostly build on the same isolated lab.

## Certifications and Training

| Credential | Issuer | Status |
|------------|--------|--------|
| CompTIA A+ (Core 1 220-1201, Core 2 220-1202) | CompTIA | Certified, December 2026 |
| Google IT Support Professional Certificate | Google / Coursera | Completed |
| ServiceNow Administration Fundamentals | ServiceNow | Training completed |
| ServiceNow ITSM Fundamentals | ServiceNow | Training completed |
| Introduction to Cybersecurity | Cisco Networking Academy | Course completed (badge) |
| Computer Hardware Basics | Cisco Networking Academy | completed, August 2026 |
| Operating Systems Basics | Cisco Networking Academy | completed, August 2026 |
| CompTIA Security+ | CompTIA | In progress |

## Blue Team / SOC Labs

| # | Lab | What it covers | Status |
|---|-----|----------------|--------|
| 1 | [Home Lab Build and Network Diagram](01-home-lab-build/) | Isolated Kali and Metasploitable lab, static IPs, snapshots | Complete |
| 2 | Nmap Scan and Wireshark Capture | Scanning a target and reading the traffic | Planned |
| 3 | Phishing Email Analysis | Pulling apart a suspicious email | Planned |
| 4 | Malicious PCAP Investigation | Finding bad activity in a packet capture | Planned |
| 5 | SSH Brute Force and Linux Log Analysis | Attacking SSH and reading the logs | Planned |
| 6 | Windows Event Logs and Sysmon | Windows logging and what to look for | Planned |
| 7 | SIEM Deployment with Wazuh | Setting up a SIEM and feeding it logs | Planned |
| 8 | Attack, Detect, and Map to MITRE ATT&CK | Running an attack, catching it, mapping it | Planned |
| 9 | Incident Response Report (Capstone) | Writing up a full incident | Planned |

## Identity and Access Management (IAM) Labs

| # | Lab | What it covers | Status |
|---|-----|----------------|--------|
| 1 | [Build the Directory](iam-01-active-directory-build/) | Windows Server domain controller, OUs, users, and groups for a fictional clinic; join a Windows 11 client | Complete |
| 2 | [Identity Help Desk Operations](iam-02-help-desk-operations/) | Password resets, unlocks, disabled accounts, lockout policies, offboarding | Complete |
| 3 | RBAC and Least Privilege | Role groups and shared folders, tested as each user | Planned |
| 4 | Delegated Administration | A Help Desk group that can reset passwords in one OU only | Planned |
| 5 | Joiner, Mover, Leaver with PowerShell | Bulk create from CSV, department moves, offboarding | Planned |
| 6 | Entra ID Tenant, MFA, and Conditional Access | Free tenant, users, groups, admin roles, MFA and MFA resets, Conditional Access policies | Planned |
| 7 | Single Sign-On with Entra ID and Okta | Connecting a SaaS app to Entra ID, plus SSO and MFA in an Okta developer account | Planned |
| 8 | Access Request and Approval Workflow | Request form, approval, fulfillment, audit trail | Planned |
| 9 | Automated Access Review (Capstone) | PowerShell script that exports memberships, flags stale and disabled accounts, and builds the review report | Planned |

## IT Support / Help Desk Labs

| # | Lab | What it covers | Status |
|---|-----|----------------|--------|
| 1 | [Ticketing with ServiceNow](it-01-servicenow-ticketing/) | Incidents in a ServiceNow developer instance: category, priority, assign, resolve, close, and a knowledge article | Complete |
| 2 | Group Policy and Mapped Drives | A GPO that maps a department drive, then a "my drive is missing" ticket fixed with gpupdate and gpresult | Planned |
| 3 | Remote Support | Enabling Remote Desktop through Group Policy, then fixing a user's issue over RDP and Remote Assistance | Planned |
| 4 | Windows Troubleshooting Toolkit | A slow PC ticket worked with Task Manager, Event Viewer, Services, SFC, and DISM | Planned |
| 5 | Network Troubleshooting | DHCP on the domain controller, a broken client connection, and the ipconfig, nslookup, and ping fixes | Planned |
| 6 | BitLocker Recovery | Encrypting the workstation, storing the recovery key in AD, and a locked out by BitLocker ticket | Planned |

## Lab Environment

- Oracle VirtualBox on a Windows 11 PC
- Kali Linux as the analyst and attacker machine
- Metasploitable 2 as the intentionally vulnerable target
- A VirtualBox internal network with no route to the internet or my home network
- Windows Server 2022 domain controller (DC01) and a Windows 11 workstation (CLIENT01) on a separate internal network for the IAM track
- A free ServiceNow Personal Developer Instance for ticketing

## Tools and Skills So Far

**Systems and Networking**

- VirtualBox and snapshots
- Kali Linux and Linux networking commands
- Static IP configuration
- Network segmentation

**Active Directory and Identity**

- Active Directory Domain Services and DNS
- OU design and security groups
- PowerShell (ActiveDirectory module)
- Domain join and workstation management
- Account lockout policy and troubleshooting (Event ID 4740)
- Password resets, account enable/disable, and offboarding

**IT Support and Ticketing**

- ServiceNow incident management (priority, SLAs, escalation, on hold)
- ServiceNow knowledge articles and approval workflow
- Groups and roles in ServiceNow (itil)
- Technical documentation

## Background

I come from Tier 2 tech support and healthcare IT, where the job went way beyond basic triage. It meant diagnosing root causes, fixing broken systems, and staying calm under pressure. Day to day, I verified user identities before touching accounts, handled lockouts and resets, and worked inside Epic with SSO. These experiences maps directly to help desk, security operations, and identity work. I'm CompTIA A+ certified and working on Security+ next (see Certifications and Training above).

## Contact

GitHub: [github.com/KBryan-sec](https://github.com/KBryan-sec)
