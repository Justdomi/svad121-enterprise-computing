# SVAD 121 – Enterprise Computing
**Ivy Tech Community College | Summer 2026**
Course: SVAD 121 – Enterprise Computing | Cloud Technology Program

---

## Overview

This repository contains labs and assignments completed during SVAD 121 – Enterprise Computing. The course covers Windows Server 2022 administration in cloud and on-premises environments, including EC2 instance deployment on AWS, Active Directory Domain Services, server roles, Hyper-V virtualization, and Windows Server Failover Clustering.

All hands-on work is performed in AWS Academy and local lab environments.

---

## Skills Demonstrated

- AWS EC2 instance provisioning (Windows Server 2022)
- RSA key pair creation and management (.pem)
- RDP remote desktop connection and troubleshooting
- Security group configuration and reuse across instances
- AWS Academy Learner Lab environment navigation
- Windows Server 2022 administration fundamentals

---

## Repository Structure

```
svad121-enterprise-computing/
├── module-01/       # AWS EC2 Windows Server 2022 instance build
└── README.md
```

---

## Lab Highlights

### Module 1 – AWS EC2 Windows Server 2022 Build

Deployed two Windows Server 2022 EC2 instances in AWS Academy (us-east-1, N. Virginia) and established simultaneous RDP connections to both.

**Instance Configurations:**

| | WinServer-01 | WinServer-02 |
|---|---|---|
| AMI | Windows Server 2022 Base | Windows Server 2022 Base |
| Instance Type | t3.micro | t3.micro |
| Region | us-east-1b | us-east-1b |
| Storage | 30 GiB gp2 | 30 GiB gp2 |
| Key Pair | WinLab-Key.pem | WinLab-Key.pem (reused) |
| Security Group | launch-wizard-1 | launch-wizard-1 (reused) |

**Process:**
- Logged into AWS Academy → launched EC2 console in us-east-1
- Created WinServer-01 with new RSA key pair (WinLab-Key.pem)
- Connected via RDP: downloaded .rdp file → decrypted Administrator password using .pem → logged in
- Created WinServer-02 reusing existing key pair and security group for future inter-instance communication
- Verified both instances running simultaneously with 3/3 status checks passed

**Troubleshooting documented:**
- RDP login failed immediately after instance reached Running state
- Root cause: Windows initialization not yet complete despite Running status
- Resolution: waited for 3/3 status checks, re-decrypted password via Get Password option
- Lesson learned: always wait for 3/3 checks and allow 3–5 minutes before RDP attempts

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| AWS Academy | Cloud lab environment |
| AWS EC2 | Windows Server 2022 instance provisioning |
| Remote Desktop Protocol (RDP) | Remote administration of Windows Server |
| RSA Key Pairs (.pem) | Secure password decryption for EC2 Windows instances |
| Windows Server 2022 | Enterprise server OS |

---

## Course Context

SVAD 121 is completed as part of the **Cloud Technology Technical Certificate** at Ivy Tech Community College (graduation August 2026). The AWS and Windows Server skills practiced here directly complement homelab work including a Windows Server Failover Cluster (WSFC) build on Proxmox targeting AD DS, iSCSI shared storage, and two-node clustering.

---

*Dominique White | domilwhit@gmail.com | [LinkedIn](https://www.linkedin.com/in/dominiquewhite) | [GitHub](https://github.com/Justdomi)*
