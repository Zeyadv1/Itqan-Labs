# 03 - FW-01, Part 2: Web GUI

This guide finishes FW-01 from its web interface: the setup wizard, names and addresses for the internal networks, web GUI access, updates and a configuration backup.

**Before you start:** [01 - FW-01, Part 1](01-fw-01-console.md) and [02 - MGMT-01](02-mgmt-01.md) are done. Everything below is done from Firefox on MGMT-01 at `https://10.77.10.1`.

> [!NOTE]
> **16 GB hosts:** after the snapshot in step 6, lower FW-01 to 1 GB of RAM and leave Suricata off.

## 1. Setup wizard

The wizard opens on the first login (or **System > Configuration > Wizard**). It loads the current settings, so it can be run again later to fix something.

| Tab | Setting | Value |
|---|---|---|
| General Information | Hostname | `fw-01` |
| | Domain | `corp.itqan.test` |
| | Timezone | Asia/Riyadh |
| | DNS Servers | empty |
| | Override DNS | unchecked |
| | Enable Resolver | checked |
| Network [WAN] | Type | DHCP |
| | Block RFC1918 Private Networks | **unchecked** |
| | Block bogon networks | checked |
| Network [LAN] | IP Address | `10.77.10.1/24` |
| | Configure DHCP server | **unchecked** |
| Deployment type | Optimize for Multiwan | unchecked |
| | Automatic DHCP/DNS registration | unchecked |
| | Optimize for IPsec | unchecked |
| Set initial password | Root Password | empty (keeps the current password) |

Click **Apply** on the last tab.

Why these values:

- **Hostname in lowercase.** Hostnames are case-insensitive and lowercase is the usual convention on a network. The VM itself is still called FW-01 in VMware.
- **No DNS servers, resolver enabled.** Unbound is the DNS resolver built into OPNsense. It resolves names directly from the root servers, so no upstream DNS is needed. Later it will forward `corp.itqan.test` to the domain controller.
- **Block RFC1918 unchecked on the WAN.** The lab WAN is VMware NAT (192.168.208.0/24), which is a private range, and the external attacker sits on it. With this option on, the firewall would drop the attacker before any test starts. On a real internet-facing WAN this stays checked.
- **No DHCP on LAN.** Only MGMT-01 belongs on the Management network and it has a static address. Without DHCP, a VM attached there by mistake gets no address.
- **Deployment type all off.** The lab has one WAN and no VPN. Automatic DHCP/DNS registration would make OPNsense answer for `corp.itqan.test` itself, while that domain will belong to the domain controller.

<details>
<summary>Screenshot: WAN settings</summary>

![WAN settings](images/fw-01/45-wizard-wan.png)
</details>

![Deployment type](images/fw-01/46-wizard-deployment.png)

When it is done, the top bar shows `root@fw-01.corp.itqan.test`.

<details>
<summary>Screenshots: wizard</summary>

![Domain in the top bar](images/fw-01/63-header-domain-fixed.png)
![Welcome](images/fw-01/44-wizard-welcome.png)
![Password](images/fw-01/47-wizard-password.png)
![Apply](images/fw-01/48-wizard-apply.png)
![Finished](images/fw-01/49-wizard-finished.png)
</details>

## 2. Name and address the internal interfaces

**Interfaces > [OPT1]** (repeat for each):

| Interface | Description | IPv4 Configuration Type | IPv4 address |
|---|---|---|---|
| OPT1 (em2) | `USERS` | Static IPv4 | `10.77.20.1/24` |
| OPT2 (em3) | `SERVERS` | Static IPv4 | `10.77.30.1/24` |
| OPT3 (em4) | `SOC` | Static IPv4 | `10.77.40.1/24` |
| OPT4 (em5) | `DMZ` | Static IPv4 | `10.77.60.1/24` |

For each one:

- check **Enable Interface**
- leave **Block private networks** and **Block bogon networks** unchecked (internal networks use private addresses)
- IPv6 Configuration Type: **None**
- IPv4 gateway rules: **Disabled** (internal networks have no upstream gateway, only the WAN does)
- **Save**, then **Apply changes** in the banner at the top

Then open **Interfaces > [LAN]** and set its description to `MGMT`. Leave the address as it is.

> [!WARNING]
> The prefix next to the IPv4 address defaults to **32**. Change it to **24**. A /32 means a network of one address, and no machine on that network could reach the firewall.

> [!IMPORTANT]
> **Save** only stores the change. Nothing is applied until you click **Apply changes**.

<details>
<summary>Screenshot: interface description</summary>

![Interface description](images/fw-01/50-opt-description.png)
</details>

![IPv4 /24](images/fw-01/51-opt-ipv4.png)

<details>
<summary>Screenshots: apply and MGMT description</summary>

![Apply changes](images/fw-01/52-opt-apply-changes.png)
![LAN renamed to MGMT](images/fw-01/53-lan-mgmt-description.png)
</details>

### Verify

**Interfaces > Overview** shows all six interfaces up with their addresses:

![Interfaces overview](images/fw-01/62-overview-final.png)

New interfaces have no firewall rules, so they block all traffic for now. Rules are added network by network as machines are built.

## 3. Restrict the web GUI to the Management network

**System > Settings > Administration > Listen Interfaces**: select **MGMT** only, confirm the warning with **I know what I am doing**, then **Save**.

The login page is now only served on 10.77.10.1. Even a machine on the Users network can't reach it.

![Listen interfaces](images/fw-01/55-listen-interfaces-warning.png)

<details>
<summary>Screenshots: administration settings</summary>

![Administration](images/fw-01/54-admin-settings.png)
![Listen interfaces set to MGMT](images/fw-01/56-listen-interfaces-mgmt.png)
</details>

Refresh the page afterwards. If it no longer loads, open the console, choose **8) Shell** and run `configctl webgui restart`.

## 4. Update

**System > Firmware > Status > Check for updates**, then **Update** and reboot when asked. The version should end up on the latest 26.7.x.

<details>
<summary>Screenshots: update list</summary>

![Firmware status](images/fw-01/57-firmware-status.png)
![Updates](images/fw-01/58-firmware-updates.png)
</details>

## 5. Back up the configuration

**System > Configuration > Backups > Download configuration** saves the whole firewall configuration as one XML file.

A VM snapshot is not a backup: it lives on the same disk as the VM and is lost with it. The XML file is small, survives a lost disk and can be restored on a fresh install or a newer version. OPNsense also keeps its own history of every change under **System > Configuration > History**.

> [!CAUTION]
> The XML contains the root password hash and certificate keys. Keep it outside the lab disk and never commit it to this repository.

## 6. Snapshot

1. Shut FW-01 down cleanly: **Power > Power Off** in the GUI or **5** on the console.
2. In VMware: **Snapshot > Take Snapshot**
   - Name: `FW-01-base`
   - Description: `Clean install, interfaces configured, updated`

A snapshot of a powered-off VM doesn't include memory, so it is smaller and faster.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Top bar shows `crop.itqan.test` | Typo in the wizard domain | Run the wizard again and correct the domain |
| DHCP server running on the Management network | Configure DHCP server was checked on the LAN tab | Run the wizard again and uncheck it |
| Internal interfaces show no IPv4 in Overview | Saved without Apply changes, or prefix left at /32 | Open each interface, set /24, Save, Apply changes |

<details>
<summary>Screenshots: the mistakes</summary>

Domain typo in the wizard:

![Domain typo](images/fw-01/59-typo-domain.png)

DHCP server left enabled on the LAN tab:

![DHCP enabled on LAN](images/fw-01/60-wizard-lan-dhcp-enabled.png)

Interfaces without addresses before Apply changes:

![Overview without addresses](images/fw-01/61-overview-no-ip.png)
</details>

---

Next: [04 - Ubuntu Server Template](04-template-ubuntu.md)
