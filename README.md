# Active Directory Home Lab

**Status: in progress, Dec 2026**

![Status](https://img.shields.io/badge/status-in%20progress%2C%20Dec%202026-yellow)

I'm building a small, isolated Windows domain on my Proxmox host to practice the account tasks a Tier 1 service desk technician handles every day: password resets, account unlocks, new users, group access, and Group Policy. I document each task in a ServiceNow-style ticket.

> **Results get filled in after the lab.** Everything below describes the plan. The checklist, results, and ticket write-ups stay empty until I finish the build.

## Goal

- Build a Windows Server domain controller and join a Windows 11 client to it.
- Practice verified password resets and account unlocks the way a service desk does them.
- Apply a basic Group Policy and confirm it reached the client.
- Write clear ticket notes with priority, SLA tracking, and resolution.

## Topology

The lab runs on an isolated Proxmox bridge, `vmbr9`, with no physical ports. It connects only the two lab VMs to each other and has no path to my live home network.

```mermaid
flowchart TB
    subgraph VMBR9["vmbr9: isolated bridge, no physical ports, no gateway"]
        DC["DC01 (VM 910)<br/>Windows Server 2025<br/>AD DS + DNS<br/>10.10.10.10"]
        PC["PC01 (VM 911)<br/>Windows 11 Enterprise<br/>10.10.10.20<br/>DNS: 10.10.10.10"]
        DC --- PC
    end
    HOME["Live home network<br/>(separate bridges, not connected to vmbr9)"]
```

| Item | Setting |
| --- | --- |
| Isolated bridge | `vmbr9`, no physical ports |
| Lab subnet | `10.10.10.0/24`, no gateway |
| Domain | `corp.lab` (NetBIOS name `CORP`) |
| DC01 | VM 910, Windows Server 2025, `10.10.10.10`, DNS `10.10.10.10` |
| PC01 | VM 911, Windows 11 Enterprise, `10.10.10.20`, DNS `10.10.10.10` |
| Host | Beelink mini PC running Proxmox VE |

I use `corp.lab` instead of `.local`, which can conflict with multicast DNS. In production, companies usually use a subdomain of a domain they own.

## Planned skills

- **AD DS and DNS:** install Active Directory Domain Services and DNS, and promote the server to a domain controller.
- **OUs:** create an `OakGlenLab` OU with `Users`, `Groups`, and `Workstations` OUs, and move PC01 into `Workstations`.
- **Users and groups:** create fictional users (Alice Morgan, Bob Carter, Carol Davis) and the `GG-Staff` and `GG-Finance` security groups.
- **Password resets:** verify identity first, reset the password, and require a change at next logon.
- **Account unlocks:** set a lockout policy, find the locked account, match it to the lockout event on the domain controller, verify identity, and unlock without changing the password.
- **Group Policy:** create and link a login banner policy to the Workstations OU, then confirm it with `gpupdate`, `gpresult`, and a restart.
- **ServiceNow-style tickets:** record caller, category, impact, urgency, priority, SLA, work notes, resolution, and close code.

## Lab checklist

- [ ] Download the Windows Server and Windows 11 evaluation ISOs
- [ ] Check host memory, disk space, and existing VMs
- [ ] Create the isolated `vmbr9` bridge with no physical ports
- [ ] Create DC01 (VM 910) and PC01 (VM 911) on `vmbr9`
- [ ] Install Windows Server on DC01 and Windows 11 on PC01
- [ ] Set DC01 to `10.10.10.10` and rename it DC01
- [ ] Install AD DS and promote DC01 to the `corp.lab` domain controller
- [ ] Verify AD services, the `corp.lab` DNS zone, and the SRV record
- [ ] Set PC01 to `10.10.10.20` with DNS `10.10.10.10` and join it to `corp.lab`
- [ ] Create the `OakGlenLab` OUs and move PC01 into `Workstations`
- [ ] Create the three fictional users and two security groups, and set memberships
- [ ] Reset Alice's password after simulated identity verification
- [ ] Set the account lockout policy and lock Bob's account from PC01
- [ ] Find and unlock Bob's account after simulated identity verification
- [ ] Create and link the login banner GPO, and confirm it applies to PC01
- [ ] Write ServiceNow-style tickets for the reset, unlock, and new-user scenarios
- [ ] (Optional) Log a practice incident in a ServiceNow Personal Developer Instance
- [ ] Copy ticket notes and screenshots off the lab, then shut down PC01 and DC01

## Tickets

Ticket write-ups go in [`tickets/`](tickets/). Start from [`tickets/TEMPLATE.md`](tickets/TEMPLATE.md). Use fictional users only, and never write passwords or MFA codes in a ticket.

## Safety rules for this lab

- Keep the lab VMs on `vmbr9` only. Never attach them to the bridges my live firewall uses.
- Use lab-only passwords and store them in a password manager.
- Keep passwords out of screenshots.

## Results

_To be filled in after the lab._

| Task | Result | Evidence |
| --- | --- | --- |
| Domain controller promoted | | |
| Client joined to domain | | |
| OUs, users, and groups created | | |
| Password reset | | |
| Account unlock | | |
| Group Policy applied | | |
| Tickets written | | |

## Lessons learned

_To be filled in after the lab._
