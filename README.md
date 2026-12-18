# NEXORA Lab

I built this lab to practice security work in an environment that looks and behaves like a real company network. NEXORA (`corp.nexora.test`) is a fictional company with users, servers, a DMZ, a SOC and its own firewall, all running in VMware Workstation on a single machine.

I use it for SOC monitoring, incident response, DFIR, red team / purple team exercises and malware analysis. Every machine has its own build page below, so the whole environment can be rebuilt from scratch.

![Network topology](docs/topology.png)

## Stack

| Component | Choice |
|---|---|
| Hypervisor | VMware Workstation Pro 17.5 |
| Firewall / router | OPNsense 26.7 |
| SIEM | Wazuh |
| Case management | DFIR-IRIS |
| Directory | Active Directory (`corp.nexora.test`) |
| Attacker | Kali Linux |
| Malware analysis | FLARE-VM, REMnux |

## Host requirements

| | Recommended | Minimum |
|---|---|---|
| RAM | 32 GB | 16 GB |
| Storage | 1 TB SSD | 500 GB SSD |
| CPU | 8 cores | 4 cores |
| Software | VMware Workstation Pro 17.5+, 7-Zip | |

Machines are never all running at once. Each exercise starts only the machines it needs (see [Running on 16 GB](#running-on-16-gb)).

## How to use this repo

Follow the build pages in order. Each page lists what the machine is for, the exact settings, the steps with screenshots, how to verify the result and the problems I hit along the way. IP addresses and hostnames match the tables below, so the pages can be followed as they are.

## Networks

| Network | VMware | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| WAN | VMnet8 (NAT) | 192.168.208.0/24 | DHCP | Internet access, external attacker |
| Management | VMnet2 | 10.77.10.0/24 | 10.77.10.1 | Admin workstation only |
| Users | VMnet3 | 10.77.20.0/24 | 10.77.20.1 | Employee workstations |
| Servers | VMnet4 | 10.77.30.0/24 | 10.77.30.1 | Domain controller, internal apps |
| SOC | VMnet5 | 10.77.40.0/24 | 10.77.40.1 | SIEM, case management, analyst |
| DMZ | VMnet7 | 10.77.60.0/24 | 10.77.60.1 | Public website and mail |
| Malware | LAN segment | 10.77.99.0/24 | none | Isolated, no route anywhere |

The host has no adapter on any lab network. I manage everything from MGMT-01 through the VMware console, so nothing inside the lab can reach my host over the network.

## Machines

| Hostname | OS | Network | IP | Role | Build page |
|---|---|---|---|---|---|
| FW-01 | OPNsense 26.7 | All | .1 on each network | Firewall, routing, IDS | [01-fw-01-opnsense](build/01-fw-01-opnsense.md) |
| MGMT-01 | Xubuntu 24.04 | Management | 10.77.10.10 | Admin workstation | in progress |
| DC-01 | Windows Server 2022 | Servers | 10.77.30.10 | AD DS, DNS, AD CS, file share | planned |
| APP-01 | Ubuntu Server | Servers | 10.77.30.20 | Internal app + MySQL | planned |
| WIN-EMP-01 | Windows 11 | Users | 10.77.20.21 | Employee workstation | planned |
| WIN-EMP-02 | Windows 11 | Users | 10.77.20.22 | Employee workstation | planned |
| DMZ-01 | Ubuntu Server | DMZ | 10.77.60.10 | Company website, mail server | planned |
| WAZUH-01 | Ubuntu Server | SOC | 10.77.40.10 | Wazuh SIEM | planned |
| SOC-01 | Ubuntu Server | SOC | 10.77.40.20 | DFIR-IRIS, Velociraptor | planned |
| ANALYST-01 | Windows 11 | SOC | 10.77.40.30 | SOC / DFIR workstation | planned |
| RED-01 | Kali Linux | WAN or Users | DHCP / 10.77.20.66 | Attacker | planned |
| MAL-WIN-01 | Windows + FLARE-VM | Malware | 10.77.99.10 | Malware analysis | planned |
| MAL-LNX-01 | REMnux | Malware | 10.77.99.20 | INetSim, analysis | planned |

## Build order

1. [VMware virtual networks](build/00-vmware-networks.md)
2. [FW-01 - OPNsense](build/01-fw-01-opnsense.md)
3. MGMT-01 - admin workstation
4. Golden images (Windows 11, Ubuntu Server)
5. DC-01 and employee workstations
6. Wazuh, DFIR-IRIS, analyst workstation
7. DMZ and internal services
8. Attacker and malware lab

## Running on 16 GB

The same design works on 16 GB with a few changes. The networks, hostnames and addresses stay identical.

| Machine | 32 GB host | 16 GB host |
|---|---|---|
| FW-01 | 2 GB, Suricata on | 1 GB after install, Suricata off |
| MGMT-01 | 2 GB | 1.5 GB |
| DC-01 | Windows Server with desktop | Windows Server Core, 2 GB |
| Employee workstations | both running | one running at a time |
| WAZUH-01 | 6 GB | 4 GB, reduced indexer heap |
| SOC-01 | 3 GB | 2 GB, Velociraptor later |

On 16 GB, generating an attack and investigating it are done as two separate phases: run the target and Wazuh during the attack, then shut the target down and start the analysis machines.
