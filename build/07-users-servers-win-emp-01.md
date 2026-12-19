# 07 - Users and Servers Firewall Policy, WIN-EMP-01

This guide does two things:

1. **Firewall policy between Users and Servers.** The Users network was fully blocked and the Servers network had a temporary allow-all rule from the [DC-01 build](06-dc-01.md#2-allow-the-servers-network-out-temporary-rule). Both get real rules: employees reach the domain controller only on the ports Active Directory needs, servers only reach the internet for updates, and everything else is blocked and logged.
2. **WIN-EMP-01**, the first employee workstation, cloned from the [Windows 11 template](05-template-windows11.md) and joined to the `corp.itqan.test` domain.

| Setting | WIN-EMP-01 |
|---|---|
| OS | Windows 11 Enterprise Evaluation, full clone of TPL-WIN11 |
| vCPU / RAM / Disk | 2 / 4 GB / 64 GB |
| Network | Users - VMnet3 |
| IP / Gateway / DNS | `10.77.20.21/24` / `10.77.20.1` / `10.77.30.10` (DC-01) |
| Domain | `corp.itqan.test`, computer object in `Itqan > Computers > Workstations` |
| Snapshot | `WIN-EMP-01-domain-joined` |

**Before you start:** DC-01 is done with the company structure (guide 06), and the Windows 11 template exists (guide 05).

> **16 GB hosts:** give WIN-EMP-01 3072 MB and run only one employee workstation at a time. The firewall part is the same.

---

# Firewall policy

Start FW-01 and MGMT-01, and log in to OPNsense from MGMT-01 (`https://10.77.10.1`).

## 1. Aliases

An **alias** is a named list of addresses or ports. Rules refer to the name, so a rule reads `AD_PORTS` instead of eleven port numbers, and changing the list in one place updates every rule that uses it.

**Firewall > Aliases > +**, create these four, then **Apply**:

| Name | Type | Content | Description |
|---|---|---|---|
| `DC01` | Host(s) | `10.77.30.10` | Domain controller |
| `LAB_NETS` | Network(s) | `10.77.0.0/16` | All internal lab networks |
| `AD_PORTS` | Port(s) | `53` `88` `123` `135` `389` `445` `464` `636` `3268` `3269` `49152:65535` | Ports clients need to reach the DC |
| `WEB_PORTS` | Port(s) | `80` `443` | Web browsing |

What each port in `AD_PORTS` is for:

| Port | Service | Used for |
|---|---|---|
| 53 | DNS | Finding the domain and the domain controller |
| 88 | Kerberos | Logins and service tickets |
| 123 | NTP | Time sync with the DC (Kerberos fails if clocks differ by more than 5 minutes) |
| 135, 49152-65535 | RPC | Domain join and many management operations |
| 389 / 636 | LDAP / LDAPS | Directory queries |
| 445 | SMB | Group Policy files from SYSVOL |
| 464 | Kerberos password change | Changing passwords |
| 3268 / 3269 | Global Catalog | Forest-wide searches |

`LAB_NETS` is used inverted in the rules: "anywhere **except** the lab networks", which means the internet. That lets a machine browse the web without being able to reach the SOC, DMZ or management networks.

![AD_PORTS](images/07-users-servers-win-emp-01/02-alias-ad-ports.png)

<details>
<summary>Screenshots: other aliases</summary>

![Aliases page](images/07-users-servers-win-emp-01/01-aliases-page.png)
![DC01](images/07-users-servers-win-emp-01/04-alias-dc01.png)
![LAB_NETS](images/07-users-servers-win-emp-01/03-alias-lab-nets.png)
![WEB_PORTS](images/07-users-servers-win-emp-01/05-alias-web-ports.png)
![Apply](images/07-users-servers-win-emp-01/06-aliases-apply.png)
</details>

---

## 2. Rules on the Users network

**Firewall > Rules**, select **USERS** in the interface list, then **+** for each rule. Create them in this order. Fields not listed keep their default (Interface origin `any`, Source port `any`, State type `keep state`).

| Field | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|
| Description | `Users to DC - AD services` | `Users to DC - ping` | `Users to internet - web` | `Users - block and log everything else` |
| Interface (rule) | USERS | USERS | USERS | USERS |
| Quick | ✅ | ✅ | ✅ | ✅ |
| Action | Pass | Pass | Pass | **Block** |
| Direction / Version | In / IPv4 | In / IPv4 | In / IPv4 | In / IPv4 |
| Protocol | TCP/UDP | ICMP | TCP | any |
| Source | USERS net | USERS net | USERS net | USERS net |
| Invert Destination | | | ✅ | |
| Destination | `DC01` | `DC01` | `LAB_NETS` | any |
| Destination Port | `AD_PORTS` | - | `WEB_PORTS` | any |
| Log | ✅ | ✅ | ✅ | ✅ |

Then **Apply**.

> [!IMPORTANT]
> **Interface (rule)** defaults to `any`. Set it to **USERS** on every rule, otherwise the rule applies to all networks.

- **Order matters.** With **Quick** checked, the first matching rule wins and the rest are skipped. The block rule must be last, or it would block everything before the allow rules are checked.
- **Why an explicit block rule.** OPNsense already blocks anything not allowed, but silently. This rule blocks **and logs**, so an employee machine trying to reach the SOC network or the firewall's web GUI shows up in the logs. That is exactly the kind of event the SOC will look for later.
- **No DNS rule to the firewall.** Employees use DC-01 as their DNS server (port 53 in rule 1). DC-01 forwards internet names to the firewall itself.
- **No rule for replies.** The firewall is stateful: it remembers each allowed connection and lets the reply back in automatically. Rules are written only for the side that starts the connection.

![Users rules](images/07-users-servers-win-emp-01/16-users-rules-list.png)
![Rule 3 with inverted destination](images/07-users-servers-win-emp-01/13-users-rule3-bottom.png)

<details>
<summary>Screenshots: Users rules, field by field</summary>

![Rules page](images/07-users-servers-win-emp-01/07-rules-page.png)
![Rule 1](images/07-users-servers-win-emp-01/08-users-rule1-top.png)
![Rule 1](images/07-users-servers-win-emp-01/09-users-rule1-bottom.png)
![Rule 2](images/07-users-servers-win-emp-01/10-users-rule2-top.png)
![Rule 2](images/07-users-servers-win-emp-01/11-users-rule2-bottom.png)
![Rule 3](images/07-users-servers-win-emp-01/12-users-rule3-top.png)
![Rule 4](images/07-users-servers-win-emp-01/14-users-rule4-top.png)
![Rule 4](images/07-users-servers-win-emp-01/15-users-rule4-bottom.png)
</details>

---

## 3. Rules on the Servers network

Select **SERVERS** in the interface list and create these three. They go below the TEMP rule from the DC-01 build, which stays for now:

| Field | Rule 1 | Rule 2 | Rule 3 |
|---|---|---|---|
| Description | `DC to firewall - DNS` | `Servers to internet - updates` | `Servers - block and log everything else` |
| Interface (rule) | SERVERS | SERVERS | SERVERS |
| Quick | ✅ | ✅ | ✅ |
| Action | Pass | Pass | **Block** |
| Direction / Version | In / IPv4 | In / IPv4 | In / IPv4 |
| Protocol | TCP/UDP | TCP | any |
| Source | `DC01` | SERVERS net | SERVERS net |
| Invert Destination | | ✅ | |
| Destination | SERVERS address | `LAB_NETS` | any |
| Destination Port | DOMAIN (53) | `WEB_PORTS` | any |
| Log | ✅ | ✅ | ✅ |

- **Rule 1** is for the DNS forwarder on DC-01. **SERVERS address** is the firewall's own IP on this network, `10.77.30.1`. The port is limited to DNS, so DC-01 can't reach anything else on the firewall, including its web GUI.
- **Rule 2** lets servers download updates and nothing else.

Then **Apply**.

<details>
<summary>Screenshots: Servers rules, field by field</summary>

![Select SERVERS](images/07-users-servers-win-emp-01/17-select-servers.png)
![Rule 1](images/07-users-servers-win-emp-01/18-servers-rule1-top.png)
![Rule 1](images/07-users-servers-win-emp-01/19-servers-rule1-bottom.png)
![Rule 2](images/07-users-servers-win-emp-01/20-servers-rule2-top.png)
![Rule 2](images/07-users-servers-win-emp-01/21-servers-rule2-bottom.png)
![Rule 3](images/07-users-servers-win-emp-01/22-servers-rule3-top.png)
![Rule 3](images/07-users-servers-win-emp-01/23-servers-rule3-bottom.png)
</details>

---

## 4. Replace the TEMP rule

The TEMP rule from the DC-01 build allows everything, and it sits above the new rules, so they never match while it is active. Take it out in this order:

1. **Disable it.** Click its enabled checkbox so the rule turns grey, then **Apply**. Disabling first means it can be switched back on in one click if the new rules break something.
2. **Test from DC-01** in PowerShell:

   ```powershell
   Resolve-DnsName microsoft.com
   Test-NetConnection www.microsoft.com -Port 443
   Test-NetConnection 10.77.10.1 -Port 443
   ```

   | Test | Expected | Proves |
   |---|---|---|
   | `Resolve-DnsName` | IP addresses returned | Rule 1 works |
   | Port 443 to microsoft.com | `TcpTestSucceeded : True` | Rule 2 works |
   | Port 443 to `10.77.10.1` | `TcpTestSucceeded : False` | Servers can't reach the management network |

   The third test **must fail**.
3. **Delete it.** Once all three results match, delete the TEMP rule (trash icon) and **Apply**. The Servers network now has only the three rules from step 3.
4. **Watch the log.** **Firewall > Log Files > Live View** shows every logged rule as it matches, with the rule description in the **Label** column, such as `Servers to internet - updates`.

![Tests on DC-01](images/07-users-servers-win-emp-01/25-dc-tests.png)
![Final Servers rules](images/07-users-servers-win-emp-01/28-servers-rules-final.png)
![Live View](images/07-users-servers-win-emp-01/26-live-view.png)

<details>
<summary>Screenshots: disabling and deleting TEMP</summary>

![Servers rules, TEMP disabled](images/07-users-servers-win-emp-01/24-servers-temp-disabled.png)
![Delete TEMP](images/07-users-servers-win-emp-01/27-delete-temp.png)
</details>

### Resulting policy

| From | To | Allowed |
|---|---|---|
| Users | DC-01 | AD ports, ping |
| Users | Internet | HTTP, HTTPS |
| DC-01 | Firewall | DNS |
| Servers | Internet | HTTP, HTTPS |
| Users, Servers | Anything else | Blocked and logged |

---

# WIN-EMP-01

## 5. Clone the template

Right-click **TPL-WIN11 > Manage > Clone**:

| Wizard screen | Setting |
|---|---|
| Clone source | An existing snapshot: `template-base` |
| Clone type | **Create a full clone** |
| Name / Location | `WIN-EMP-01`, in `<lab folder>\VMs\WIN-EMP-01` |

The linked clone option is greyed out because the template is encrypted for its virtual TPM (see [Troubleshooting](#troubleshooting)). VMware may ask for the template's encryption password. The clone keeps the same encryption password.

Before powering it on, open **Settings**:

| Setting | Value |
|---|---|
| Network Adapter | **Custom: VMnet3** (Users), **Connect at power on** checked |
| Memory | 4096 MB |

The template's adapter was on NAT and disconnected. The workstation has to sit in the Users network so all its traffic goes through the firewall rules above.

![Full clone](images/07-users-servers-win-emp-01/32-clone-full.png)
![VM settings](images/07-users-servers-win-emp-01/34-vm-settings.png)

<details>
<summary>Screenshots: clone wizard</summary>

![Clone menu](images/07-users-servers-win-emp-01/29-clone-menu.png)
![Clone wizard](images/07-users-servers-win-emp-01/30-clone-wizard.png)
![Clone source](images/07-users-servers-win-emp-01/31-clone-source.png)
![Name and location](images/07-users-servers-win-emp-01/33-clone-name.png)
</details>

---

## 6. First-run setup (OOBE)

Because the template was sysprepped, the clone starts with the Windows first-run screens and generates its own **SID** (unique machine identifier).

| Screen | Choice |
|---|---|
| Country or region | Saudi Arabia |
| Keyboard layout | US |
| Second keyboard layout | Arabic (Saudi Arabia) |
| Network | **I don't have internet**, then continue with limited setup |
| Name | `setup` |
| Password | a temporary password |
| Privacy | everything off |

- **No internet at this point is expected.** The Users network has no DHCP, so the VM has no IP address yet.
- **Why a `setup` account.** Windows always creates a new local account during first-run setup. This one is only used to configure the machine and is deleted after the domain join. Employees log in with their domain accounts.

If **I don't have internet** doesn't appear, press **Shift + F10** and run `start ms-cxh:localonly` to open the local account window.

<details>
<summary>Screenshots: OOBE</summary>

![No internet](images/07-users-servers-win-emp-01/38-oobe-no-internet.png)
![Account name](images/07-users-servers-win-emp-01/40-oobe-account.png)
![Region](images/07-users-servers-win-emp-01/35-oobe-region.png)
![Keyboard](images/07-users-servers-win-emp-01/36-oobe-keyboard.png)
![Second keyboard](images/07-users-servers-win-emp-01/37-oobe-second-keyboard.png)
![License](images/07-users-servers-win-emp-01/39-oobe-license.png)
![Password](images/07-users-servers-win-emp-01/41-oobe-password.png)
![Privacy](images/07-users-servers-win-emp-01/42-oobe-privacy.png)
</details>

---

## 7. IP address, name and activation

Open **PowerShell as Administrator** (the first account created in setup is a local administrator). Check the adapter name with `Get-NetAdapter`, then:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.77.20.21 -PrefixLength 24 -DefaultGateway 10.77.20.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.77.30.10
Set-TimeZone -Id "Arab Standard Time"
Rename-Computer -NewName "WIN-EMP-01" -Restart
```

**DNS points to DC-01, not the firewall.** Domain members find the domain controller through special DNS records (SRV records) that live on DC-01, and the Users rules only allow DNS to DC-01.

After the restart, test and activate:

```powershell
Resolve-DnsName corp.itqan.test
Test-NetConnection 10.77.30.10 -Port 389
Test-NetConnection www.microsoft.com -Port 443
slmgr /ato
```

| Test | Expected |
|---|---|
| `Resolve-DnsName` | `10.77.30.10` |
| Port 389 to DC-01 | `True` (Users rule 1) |
| Port 443 to the internet | `True` (Users rule 3) |
| `slmgr /ato` | **Product activated successfully** |

Until the evaluation is activated online, the desktop shows **Windows License is expired** in the corner. `slmgr /ato` activates it and starts the 90-day evaluation period.

![Tests and activation](images/07-users-servers-win-emp-01/43-tests-activation.png)

---

## 8. Join the domain

```powershell
Add-Computer -DomainName "corp.itqan.test" -Credential "ITQAN\adm.fahad" -Restart
```

Joining a computer needs rights in Active Directory, so the separate admin account `adm.fahad` is used. Real companies usually have a dedicated join account with fewer rights. Overly broad join permissions are a known attack path, which will come back in a scenario later.

<details>
<summary>Screenshot: Add-Computer</summary>

![Add-Computer](images/07-users-servers-win-emp-01/44-add-computer.png)
</details>

---

## 9. Verify and clean up

After the restart, choose **Other user** and log in as `ITQAN\adm.fahad` (Domain Admins are local administrators on every domain computer). In PowerShell as Administrator:

```powershell
whoami
(Get-CimInstance Win32_ComputerSystem).Domain
Remove-LocalUser -Name "setup"
```

`whoami` returns `itqan\adm.fahad` and the domain is `corp.itqan.test`. The temporary `setup` account is removed.

On DC-01, **Active Directory Users and Computers > Itqan > Computers > Workstations** shows **WIN-EMP-01**. It landed there instead of the default `Computers` container because of `redircmp` in the [DC-01 guide](06-dc-01.md#11-company-structure-ous-groups-and-users).

Sign out and log in as an employee, `ITQAN\ahmed.alharbi`, to confirm domain logins work.

![whoami and cleanup](images/07-users-servers-win-emp-01/45-whoami-remove-setup.png)
![WIN-EMP-01 in Workstations](images/07-users-servers-win-emp-01/46-aduc-workstations.png)

---

## 10. Snapshot

Shut down WIN-EMP-01 and take a snapshot named **`WIN-EMP-01-domain-joined`**.

<details>
<summary>Screenshot: snapshot</summary>

![Snapshot](images/07-users-servers-win-emp-01/47-snapshot.png)
</details>

---

## Troubleshooting

### Linked clone not available

**What happened:** the clone wizard had **Create a linked clone** greyed out, with the message *"You cannot make a linked clone of an encrypted virtual machine."*

**Cause:** Windows 11 requires a TPM, and VMware only adds a virtual TPM to a VM that is at least partly encrypted. The template was built with **Only the files needed to support a TPM are encrypted**, and VMware doesn't allow linked clones of any encrypted VM.

**What we did:** used a **full clone**. It takes a few minutes and about 25 to 35 GB per workstation instead of a few GB, but each clone is independent of the template. Removing the encryption would also remove the TPM, which breaks Windows 11 feature updates and the BitLocker and Credential Guard scenarios planned later, so it wasn't an option.
