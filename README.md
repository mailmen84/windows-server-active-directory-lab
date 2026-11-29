# Windows Server & Active Directory Lab

Windows Server and Active Directory administration – hands-on learning and homelab documentation.

## Project Overview

This project is dedicated to learning Windows Server administration, Active Directory, networking, PowerShell, and enterprise IT infrastructure through practical hands-on experience in a personal homelab.

The project follows a structured, step-by-step learning approach, starting with fundamental concepts and progressing towards advanced system administration.

## Project Objectives

- Install and configure Windows Server.
- Understand Windows Server networking.
- Deploy and manage Active Directory Domain Services.
- Build a functional domain environment.
- Join Windows computers to the domain.
- Manage users, computers, groups, and organisational units.
- Configure DNS and DHCP services.
- Create and manage Group Policy Objects.
- Manage file servers and access permissions.
- Develop PowerShell administration and automation skills.
- Implement security best practices.
- Learn backup and disaster recovery procedures.
- Develop practical troubleshooting skills.
- Create professional technical documentation.

## Homelab Infrastructure

| Component | Technology |
|-----------|------------|
| Hypervisor | Proxmox VE |
| Virtualisation Server | HP ProLiant DL380 Gen9 |
| Server Operating System | Windows Server |
| Storage Server | Dell PowerEdge R730 |
| Storage Operating System | TrueNAS SCALE |
| Router and Firewall | pfSense |
| DNS Service | Pi-hole |
| Network Switches | Cisco |
| Network Segmentation | VLANs |
| Client Operating Systems | Windows and Linux |
| Automation | PowerShell |
| Version Control | Git and GitHub |

The existing Windows Server virtual machine will be evaluated before deployment. A dedicated physical server may be considered if required.

## Learning Methodology

The project combines theoretical knowledge with practical laboratory exercises.

Where technically possible and safe, administrative tasks will be performed using two different methods:

- Graphical User Interface (GUI).
- PowerShell command-line administration.

Each exercise will include:

- Learning objectives.
- Theoretical background.
- Practical configuration.
- Command explanations.
- Configuration verification.
- Troubleshooting.
- Technical documentation.

Progression to the next task requires successful verification and confirmation that the current topic is understood.

## Learning Roadmap

| Module | Topic | Status |
|--------|-------|--------|
| 00 | GitHub and Project Organisation | Completed |
| 01 | Windows Server Environment Preparation | In Progress |
| 02 | Network Configuration | Not Started |
| 03 | Active Directory Fundamentals | Not Started |
| 04 | User and Group Management | Not Started |
| 05 | Computer and Domain Management | Not Started |
| 06 | Group Policy Management | Not Started |
| 07 | DNS and DHCP Services | Not Started |
| 08 | File Servers and Permissions | Not Started |
| 09 | PowerShell and Automation | Not Started |
| 10 | Security and Backup | Not Started |
| 11 | Advanced Active Directory Administration | Not Started |
| 12 | Real-World Administration Scenarios | Not Started |

The detailed step list is in [`LEARNING_ROADMAP.md`](LEARNING_ROADMAP.md).

## Project Documentation

The repository contains the following project management files:

- [`README.md`](README.md) — Project overview.
- [`PROJECT_INSTRUCTIONS.md`](PROJECT_INSTRUCTIONS.md) — Learning rules and project requirements.
- [`LEARNING_ROADMAP.md`](LEARNING_ROADMAP.md) — Detailed learning programme.
- [`PROGRESS.md`](PROGRESS.md) — Learning progress and current project status.

Additional directories will be created as required throughout the project.

All repository documentation, scripts, comments, filenames, diagrams and commit messages will be written in English.

## Security

All configuration changes will be carefully planned and verified to minimise disruption to existing homelab services.

Sensitive information, passwords, authentication tokens and private keys must never be committed to this repository.

Potentially disruptive configurations will be tested in an isolated environment before implementation.

## Official Learning Resources

- [Microsoft Learn](https://learn.microsoft.com/)
- [Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/)
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Proxmox Documentation](https://pve.proxmox.com/pve-docs/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)

## Career Development

The long-term objective of this project is to develop the practical skills required for a Junior Windows System Administrator role and establish a strong foundation for further professional development in systems administration, networking, infrastructure engineering and IT automation.

This repository also serves as a technical learning journal and professional IT portfolio.

## Project Status

**Status:** In Progress

**Current Module:** Module 01 — Windows Server Environment Preparation

**Project Started:** November 2026
