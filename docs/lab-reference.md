# Lab Reference

The current, as-built state of Itqan Lab: what exists, how it is configured and what is reachable from where. The build guides explain how each piece was built. This page is the quick reference used when planning attack scenarios and investigations.

Updated after every build step. Last update: WIN-EMP-01 joined to the domain.

## Machines

| Hostname | OS | Network | IP | Status | Snapshots |
|---|---|---|---|---|---|
| FW-01 | OPNsense 26.7 | All | `.1` on each network | Built | `FW-01-base` |
| MGMT-01 | Xubuntu 26.10 | Management | 10.77.10.10 | Built | `MGMT-01-base` |
| TPL-UBUNTU-2404 | Ubuntu Server 24.04.5 | none | - | Template | `template-base` |
| TPL-WIN11 | Windows 11 Enterprise Evaluation | none | - | Template | `template-base` |
| DC-01 | Windows Server 2022 Standard Evaluation | Servers | 10.77.30.10 | Built | `DC-01-ad-ready`, `DC-01-structure` |
| WIN-EMP-01 | Windows 11 Enterprise Evaluation | Users | 10.77.20.21 | Built | `WIN-EMP-01-domain-joined` |
| WIN-EMP-02 | Windows 11 | Users | 10.77.20.22 | Planned | |
| APP-01 | Ubuntu Server | Servers | 10.77.30.20 | Planned | |
| DMZ-01 | Ubuntu Server | DMZ | 10.77.60.10 | Planned | |
| WAZUH-01 | Ubuntu Server | SOC | 10.77.40.10 | Planned | |
| SOC-01 | Ubuntu Server | SOC | 10.77.40.20 | Planned | |
| ANALYST-01 | Windows 11 | SOC | 10.77.40.30 | Planned | |
| RED-01 | Kali Linux | WAN or Users | DHCP / 10.77.20.66 | Planned | |
| MAL-WIN-01, MAL-LNX-01 | FLARE-VM, REMnux | Malware | 10.77.99.10 / .20 | Planned | |

Static IPs everywhere. There is no DHCP on the internal networks.

## Active Directory

| Item | Value |
|---|---|
| Domain / NetBIOS | `corp.itqan.test` / `ITQAN` |
| Domain controller | DC-01, also the domain's DNS server |
| Functional level | Windows Server 2016 |
| New computers | `OU=Workstations,OU=Computers,OU=Itqan` (set with `redircmp`) |

```
corp.itqan.test
└── Itqan
    ├── Admins              adm.fahad
    ├── Computers
    │   ├── Servers         (empty, DC-01 stays in Domain Controllers)
    │   └── Workstations    WIN-EMP-01
    ├── Groups              GG-IT, GG-HR, GG-Finance, GG-Sales
    ├── Service Accounts    (empty)
    └── Users
        ├── Finance
        ├── HR
        ├── IT
        └── Sales
```

### Users

| Name | Username | Department | Title | Groups |
|---|---|---|---|---|
| Ahmed Alharbi | `ahmed.alharbi` | IT | IT Support Specialist | GG-IT |
| Fahad Aldosari | `fahad.aldosari` | IT | Systems Administrator | GG-IT |
| Sara Alqahtani | `sara.alqahtani` | HR | HR Manager | GG-HR |
| Lama Almutairi | `lama.almutairi` | HR | HR Specialist | GG-HR |
| Khalid Alotaibi | `khalid.alotaibi` | Finance | Finance Manager | GG-Finance |
| Reem Alzahrani | `reem.alzahrani` | Finance | Accountant | GG-Finance |
| Noura Alshehri | `noura.alshehri` | Sales | Sales Manager | GG-Sales |
| Omar Alghamdi | `omar.alghamdi` | Sales | Sales Representative | GG-Sales |
| Fahad Aldosari (Admin) | `adm.fahad` | - | - | Domain Admins |

### Local accounts

| Machine | Account | Notes |
|---|---|---|
| Windows clones | `labadmin` | Local administrator from TPL-WIN11, same on every clone |
| Linux clones | template user | Created during the Ubuntu template install, same on every clone |
| DC-01 | `ITQAN\Administrator` | Built-in domain administrator |
| FW-01 | `root` | OPNsense web GUI and console |

Passwords are never stored in this repository.

## Firewall

Default deny between networks. Rules are per interface, first match wins, and every custom rule logs.

### Aliases

| Name | Type | Content |
|---|---|---|
| `DC01` | Host | 10.77.30.10 |
| `LAB_NETS` | Network | 10.77.0.0/16 |
| `AD_PORTS` | Ports | 53, 88, 123, 135, 389, 445, 464, 636, 3268, 3269, 49152-65535 |
| `WEB_PORTS` | Ports | 80, 443 |

### Rules

| Interface | # | Action | Protocol | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|---|
| MGMT | 1 | Pass | any | MGMT net | any | any | Default allow (OPNsense LAN default, IPv4 and IPv6) |
| USERS | 1 | Pass | TCP/UDP | USERS net | DC01 | AD_PORTS | Users to DC - AD services |
| USERS | 2 | Pass | ICMP | USERS net | DC01 | - | Users to DC - ping |
| USERS | 3 | Pass | TCP | USERS net | not LAB_NETS | WEB_PORTS | Users to internet - web |
| USERS | 4 | Block | any | USERS net | any | any | Users - block and log everything else |
| SERVERS | 1 | Pass | TCP/UDP | DC01 | SERVERS address | 53 | DC to firewall - DNS |
| SERVERS | 2 | Pass | TCP | SERVERS net | not LAB_NETS | WEB_PORTS | Servers to internet - updates |
| SERVERS | 3 | Block | any | SERVERS net | any | any | Servers - block and log everything else |
| SOC, DMZ | - | - | - | - | - | - | No rules yet, everything blocked |

The OPNsense web GUI listens only on the MGMT interface.

### DNS

| Client | Asks | For `corp.itqan.test` | For the internet |
|---|---|---|---|
| Domain members (Users, Servers) | DC-01 | Answered by DC-01 | DC-01 forwards to FW-01 |
| MGMT-01 and other networks | FW-01 (Unbound) | Forwarded to DC-01 | Resolved by FW-01 |

## Logging

| Source | Where | Status |
|---|---|---|
| Firewall rule matches | FW-01, Firewall > Log Files | Active |
| Windows event logs | Local on each machine | Default audit policy, not collected yet |
| Wazuh, Sysmon, auditd | WAZUH-01 | Planned |

## Weak points as built

Kept on purpose or not fixed yet. Each one is a starting point for a scenario.

- All employees share the same password.
- `labadmin` has the same password on every Windows clone (no LAPS), so one compromised workstation gives local admin on all of them.
- `adm.fahad` is a Domain Admin and is also used to join computers to the domain.
- The Management network can reach every network (OPNsense default allow rule).
- Windows logs are not collected centrally, so for now only the firewall sees activity.
