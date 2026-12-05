# Active Directory Home Lab
 
I built this lab to get hands-on experience with Active Directory. It simulates a small office: one domain controller, one domain-joined Windows 11 workstation, and a set of test users and groups.
 
## Overview
 
In this project, I created and managed a simple Active Directory home lab using Oracle VirtualBox virtual machines (VMs) running Windows Server 2025 and Windows 11 Pro.
 
This lab demonstrates and refines hands-on skills in:
 
- Virtual networking
- Virtualization with VirtualBox
- Windows Server installation and configuration
- Domain controller setup
- Domain Name System (DNS) configuration
- Active Directory Domain Services

## Network Diagram

<img width="2400" height="1520" alt="Active Directory lab network image" src="https://github.com/user-attachments/assets/5d73f5cb-55f3-42ab-83e9-28e0bf095fb1" />

## Goals
 
- Deploy a Windows Server 2025 domain controller with Active Directory Domain Services and DNS.
- Design an Organizational Unit (OU) structure and create users and security groups.
- Perform common help desk tasks: password resets and account unlocks.
- Join a Windows 11 client to the domain and sign in with domain accounts.

## Lab Environment
 
| VM Name  | Operating System                | IP Address       | Role                       |
|----------|---------------------------------|------------------|----------------------------|
| **DC01** | Windows Server 2025 Standard    | `192.168.56.10`  | Domain controller, DNS     |
| **CL01** | Windows 11 Pro                  | `192.168.56.110` | Domain-joined workstation  |

Each VM has two network adapters: Host-Only for lab communication and NAT for internet access. This keeps the lab from interfering with my home network.
 
## Technologies Used
 
- Oracle VirtualBox
- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services

## Skills Demonstrated
 
- Active Directory management (users, groups, and OUs)
- User account administration (password resets, unlocks, enabling and disabling accounts)
- Windows 11 Pro and Windows Server installation and configuration
- DNS configuration
- Domain controller setup
- Joining Windows clients to a domain
- Virtualization with VirtualBox
- Static IP addressing
- Technical documentation

## Project Summary
 
### Building the Domain Controller
 
- Installed Windows Server 2025 (Desktop Experience) on a new VM and set a static IP address.
- Installed the Active Directory Domain Services role and promoted the server to a domain controller with a new forest, `homelab.local`.
- DNS was installed as part of promotion, and the server was configured to use itself as its DNS server.

#### DC01 Active Directory install and domain controller promotion

<img width="1024" height="854" alt="DC01 Active Directory install and promotion to domain controller" src="https://github.com/user-attachments/assets/ccfdcec3-f421-41c7-a85b-d5149894033c" />

### Configuring Active Directory
 
- Created an example office with Accounts OU and Groups OU.
- Created six test user accounts across the OUs.
- Created security groups: Finance, HR, and IT.

#### Accounts

<img width="1026" height="851" alt="Active Directory account ou image" src="https://github.com/user-attachments/assets/9559f200-2f9a-420e-a89c-494538c40c9c" />

#### Groups

<img width="1026" height="851" alt="Active Directory group ou image" src="https://github.com/user-attachments/assets/77deff32-5a7b-4d8a-9922-2ef632950e4a" />

### Joining a Client to the Domain
 
- Installed Windows 11 Pro on a new VM and set the DNS server to the domain controller's IP address (`192.168.56.10`).
- Joined the machine to `homelab.local` and signed in with a domain account.
- Confirmed the computer object appeared in Active Directory.

#### Domain-joined workstation

<img width="1026" height="851" alt="Active Directory joined workstation" src="https://github.com/user-attachments/assets/d11f9576-c2a6-41b8-8981-e78c9b1723f4" />

### Performing Help Desk Tasks
 
- Reset passwords.
- Added and removed users from OUs and groups.
- Locked and unlocked accounts.
- Disabled and enabled accounts.
- Searched for specific objects across the domain.

#### Resetting Natalie Johnson's account password

<img width="1026" height="851" alt="Resetting account password" src="https://github.com/user-attachments/assets/d38340c4-eb04-4b79-8348-3d90de8a1e61" />

#### Adding Natalie Johnson to the HR group

<img width="1026" height="851" alt="Adding an account to a group" src="https://github.com/user-attachments/assets/76ed8b2d-5941-4031-8361-0293101fadbe" />

#### Unlocking Natalie Johnson's account

<img width="1026" height="851" alt="Unlocking an account" src="https://github.com/user-attachments/assets/48e87603-ff6e-4d99-92ab-2162b71110b8" />

## Lessons Learned
 
Throughout this project, I deepened my understanding of:
 
- How to use VirtualBox to create a testing environment
- How Active Directory is set up and used
- How users, OUs, and groups work and how they not only help enforce security but also provide utility to an organization
- How DNS allows a client to find and join a domain
- How common help desk tasks, like password resets and account unlocks, are handled in Active Directory
