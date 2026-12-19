# Itqan Lab

A virtual enterprise network built at home to practice security operations end to end: monitoring, detection, incident response, forensics, offensive testing and malware analysis.

Itqan (`corp.itqan.test`) is a fictional company with segmented networks, an Active Directory domain, employee workstations, public-facing services in a DMZ and a SOC that monitors all of it. Everything runs in VMware Workstation on a single host, and every machine is documented step by step so the environment can be rebuilt from scratch.

![Network topology](docs/topology.png)

## Using this repository

- **To rebuild the lab**, follow the [build guides](#build-guides) in order. Each one lists exact settings, commands and screenshots, and records the problems hit along the way.
- **For the current state** of the lab (machines, accounts, OUs, firewall rules, DNS, snapshots), see the [lab reference](docs/lab-reference.md). Attack scenarios and investigation reports will build on it.

## What this lab covers

| Area | What I practice here |
|---|---|
| Network security | Segmentation, firewall policy, IDS on the perimeter |
| SOC operations | Log collection with Wazuh, alert triage, writing detection rules |
| Incident response | Handling an alert from detection to closure, case tracking in DFIR-IRIS |
| Digital forensics | Memory and disk analysis of compromised machines |
| Offensive security | External and internal penetration testing, Active Directory attacks |
| Purple teaming | Running attacks and checking what the SOC detects and what it misses |
| Malware analysis | Static and dynamic analysis in an isolated network |

## Design decisions

- **Segmented like a real company.** Users, servers, SOC, DMZ and management each have their own network. Every packet between them goes through the firewall, so access is controlled and logged.
- **Isolated management.** The host has no adapter on any lab network. Administration is done from a dedicated VM (MGMT-01), and no other network can reach the management network.
- **Realistic analyst workflow.** Investigations are done from an analyst workstation inside the SOC network, with alerts in Wazuh and cases in DFIR-IRIS.
- **One attacker, two positions.** The Kali VM moves between the WAN (external test) and the Users network (assumed breach) by switching its network adapter.
- **Malware stays contained.** The malware lab is a VMware LAN segment with no route to any other network, with REMnux simulating internet services.

## Progress

| Stage | Status |
|---|---|
| VMware virtual networks | Done |
| FW-01 - OPNsense (install, interfaces, web GUI) | Done |
| MGMT-01 - admin workstation | Done |
| FW-01 - firewall policy | In progress (Users and Servers done) |
| Ubuntu Server template | Done |
| Windows 11 template | Done |
| DC-01 - domain controller (AD DS, DNS, company structure) | Done |
| WIN-EMP-01 - first employee workstation, domain-joined | Done |
| WIN-EMP-02 | Planned |
| SOC stack (Wazuh, DFIR-IRIS, analyst workstation) | Planned |
| DMZ and internal services | Planned |
| Attacker and malware lab | Planned |
| Attack scenarios and investigation reports | Planned |

## Build guides

Follow them in order. The numbers are the build order, and each guide ends with a link to the next one. Each guide covers the purpose of the machine, exact settings, steps with screenshots, verification and troubleshooting.

- **00** - [VMware virtual networks](build/00-vmware-networks.md)
- **01** - [FW-01, part 1: install and console](build/01-fw-01-console.md)
- **02** - [MGMT-01, admin workstation](build/02-mgmt-01.md)
- **03** - [FW-01, part 2: web GUI](build/03-fw-01-web-gui.md)
- **04** - [Ubuntu Server template](build/04-template-ubuntu.md)
- **05** - [Windows 11 template](build/05-template-windows11.md)
- **06** - [DC-01, domain controller](build/06-dc-01.md)
- **07** - [Users and Servers firewall policy, WIN-EMP-01](build/07-users-servers-win-emp-01.md)

## Stack

| Component | Choice |
|---|---|
| Hypervisor | VMware Workstation Pro 26H2 |
| Firewall / router / IDS | OPNsense 26.7, Suricata |
| SIEM | Wazuh |
| Case management | DFIR-IRIS |
| Endpoint forensics | Velociraptor, KAPE, Volatility 3 |
| Directory | Active Directory (`corp.itqan.test`) |
| Attacker | Kali Linux |
| Malware analysis | FLARE-VM, REMnux |

## Networks

| Network | VMware | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| WAN | VMnet8 (NAT) | 192.168.208.0/24 | DHCP | Internet access, external attacker |
| Management | VMnet2 | 10.77.10.0/24 | 10.77.10.1 | Administration only |
| Users | VMnet3 | 10.77.20.0/24 | 10.77.20.1 | Employee workstations |
| Servers | VMnet4 | 10.77.30.0/24 | 10.77.30.1 | Domain controller, internal apps |
| SOC | VMnet5 | 10.77.40.0/24 | 10.77.40.1 | SIEM, case management, analyst |
| DMZ | VMnet7 | 10.77.60.0/24 | 10.77.60.1 | Public website and mail |
| Malware | LAN segment | 10.77.99.0/24 | none | Isolated, no route anywhere |

## Machines

| Hostname | OS | Network | IP | Role |
|---|---|---|---|---|
| FW-01 | OPNsense 26.7 | All | .1 on each network | Firewall, routing, IDS |
| MGMT-01 | Xubuntu 26.10 | Management | 10.77.10.10 | Admin workstation |
| DC-01 | Windows Server 2022 Standard | Servers | 10.77.30.10 | AD DS, DNS, AD CS, file share |
| APP-01 | Ubuntu Server | Servers | 10.77.30.20 | Internal app, MySQL |
| WIN-EMP-01 | Windows 11 | Users | 10.77.20.21 | Employee workstation |
| WIN-EMP-02 | Windows 11 | Users | 10.77.20.22 | Employee workstation |
| DMZ-01 | Ubuntu Server | DMZ | 10.77.60.10 | Company website, mail server |
| WAZUH-01 | Ubuntu Server | SOC | 10.77.40.10 | Wazuh SIEM |
| SOC-01 | Ubuntu Server | SOC | 10.77.40.20 | DFIR-IRIS, Velociraptor |
| ANALYST-01 | Windows 11 | SOC | 10.77.40.30 | SOC and DFIR workstation |
| RED-01 | Kali Linux | WAN or Users | DHCP / 10.77.20.66 | Attacker |
| MAL-WIN-01 | Windows, FLARE-VM | Malware | 10.77.99.10 | Malware analysis |
| MAL-LNX-01 | REMnux | Malware | 10.77.99.20 | INetSim, analysis |

## Templates

Servers and workstations are cloned from prepared templates instead of being installed one by one. Linux servers are linked clones and take about a minute. Windows workstations are full clones, because VMware can't link-clone the encrypted Windows template that holds the virtual TPM. See the [Ubuntu template guide](build/04-template-ubuntu.md#why-a-template) for why and how.

| Template | OS | Used for |
|---|---|---|
| TPL-UBUNTU-2404 | Ubuntu Server 24.04.5 LTS | APP-01, DMZ-01, WAZUH-01, SOC-01 |
| TPL-WIN11 | Windows 11 Enterprise Evaluation | WIN-EMP-01, WIN-EMP-02, ANALYST-01 |

## Firewall policy

Default deny between networks, only the flows below are allowed. Rules are added network by network as machines are built. The exact rules in place are in the [lab reference](docs/lab-reference.md#firewall).

| From | To | Allowed | Status |
|---|---|---|---|
| Management | Internal networks | Admin access (web GUIs, SSH, RDP) | In place (allow all for now) |
| Any other network | Management | Nothing | In place |
| WAN | DMZ | HTTP, HTTPS, SMTP (port forwards) | Planned |
| Users | Servers | DNS, Kerberos, LDAP, SMB, internal app | In place for DC-01 |
| Users | Internet | HTTP, HTTPS | In place |
| Servers | Internet | HTTP, HTTPS (updates) | In place |
| DMZ | Users, Servers | Nothing | In place (no rules) |
| All endpoints | WAZUH-01 | Agent traffic (1514, 1515) | Planned |
| SOC | Users, Servers, DMZ | Investigation and evidence collection | Planned |
| Malware | Anywhere | No route | Planned |

## Host requirements

| | Recommended | Minimum |
|---|---|---|
| RAM | 32 GB | 16 GB |
| Storage | NVMe SSD, 500 GB free | SATA SSD, 250 GB free |
| Software | VMware Workstation Pro 17.5+, 7-Zip | |

Machines never run all at once. Each exercise starts only what it needs.

<details>
<summary>Running the lab on 16 GB</summary>

The design stays the same: same networks, hostnames and addresses. Only memory and the number of running machines change.

| Machine | 32 GB host | 16 GB host |
|---|---|---|
| FW-01 | 2 GB, Suricata on | 1 GB after install, Suricata off |
| MGMT-01 | 2 GB | 1.5 GB |
| DC-01 | Windows Server with desktop | Windows Server Core, 2 GB |
| Employee workstations | both running | one at a time |
| WAZUH-01 | 6 GB | 4 GB, reduced indexer heap |
| SOC-01 | 3 GB | 2 GB, Velociraptor added later |

On 16 GB, attacks and investigations run as two phases: the target and Wazuh run during the attack, then the target is shut down and the analysis machines are started.
</details>

## Repository structure

```
.
├── README.md
├── docs/
│   ├── topology.png / .svg        network diagram
│   └── lab-reference.md           current state of the lab
└── build/
    ├── 00-vmware-networks.md      one guide per step, numbered in build order
    ├── 01-fw-01-console.md
    ├── 02-mgmt-01.md
    ├── 03-fw-01-web-gui.md
    ├── 04-template-ubuntu.md
    ├── 05-template-windows11.md
    ├── 06-dc-01.md
    ├── 07-users-servers-win-emp-01.md
    └── images/                    screenshots, one folder per guide
```
