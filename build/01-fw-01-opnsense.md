# 01 - FW-01 (OPNsense)

FW-01 is the firewall and router of the lab. It has one interface on every network and is the gateway (`.1`) for each of them, so all traffic between networks passes through it. That is what makes it possible to control what each network can reach and to send firewall logs to Wazuh later.

| Setting | Value |
|---|---|
| OS | OPNsense 26.7 (amd64) |
| vCPU / RAM / Disk | 2 / 2 GB / 20 GB |
| Interfaces | 6 (WAN + 5 internal) |
| Web GUI | https://10.77.10.1 (reachable from the Management network only) |

**Before you start:** complete [00 - VMware Virtual Networks](00-vmware-networks.md) and install [7-Zip](https://www.7-zip.org/) on the host.

This guide has two parts. Part 1 (steps 1 to 7) is done from the VMware console. Part 2 needs the web GUI, which is only reachable from the Management network, so [MGMT-01](02-mgmt-01.md) is built in between.

> [!NOTE]
> **16 GB hosts:** install with 2 GB, then lower FW-01 to 1 GB after the final snapshot, and leave Suricata off.

---

# Part 1 - Console

## 1. Download and verify the ISO

1. Go to https://opnsense.org/download/ and select:
   - System architecture: **amd64**
   - Image type: **dvd**
   - Mirror: any nearby mirror
2. From the same mirror, download:
   - `OPNsense-26.7-dvd-amd64.iso.bz2` (the image)
   - `OPNsense-26.7-checksums-amd64.sha256` (the checksums)
3. In PowerShell, inside the download folder, calculate the hash:

   ```powershell
   certutil -hashfile OPNsense-26.7-dvd-amd64.iso.bz2 SHA256
   ```

4. Open the `.sha256` file in Notepad and compare the result with the `dvd-amd64.iso.bz2` line. They must match exactly. If they don't, download the image again.
5. Extract the `.iso` with 7-Zip (VMware cannot boot a `.bz2` file) and keep it in a dedicated ISO folder.

<details>
<summary>Screenshots: download page</summary>

![SHA256 check](images/01-fw-01/02-sha256-verify.png)
![Download page](images/01-fw-01/01-download-page.png)
</details>

---

## 2. Create the VM

**File > New Virtual Machine**, then:

| Wizard screen | Setting |
|---|---|
| Configuration | Custom (advanced) |
| Hardware compatibility | default (Workstation 17.5 or later) |
| Guest OS installation | I will install the operating system later |
| Guest OS | Other > FreeBSD 14 64-bit (latest FreeBSD in the list) |
| Name / Location | `FW-01`, in its own folder: `<lab folder>\VMs\FW-01` |
| Processors | 2 vCPU in total |
| Memory | 2048 MB |
| Network type | NAT |
| I/O controller / Disk type | defaults |
| Disk | Create a new virtual disk, 20 GB, store as a single file |

On the last screen click **Customize Hardware** instead of Finish.

<details>
<summary>Screenshots: wizard screens</summary>

![Custom configuration](images/01-fw-01/03-wizard-custom.png)
![Hardware compatibility](images/01-fw-01/04-hw-compatibility.png)
![Install OS later](images/01-fw-01/05-install-later.png)
![Guest OS](images/01-fw-01/06-guest-os-freebsd.png)
![Name and location](images/01-fw-01/07-name-location.png)
![Processors](images/01-fw-01/08-processors.png)
![Memory](images/01-fw-01/09-memory.png)
![Network](images/01-fw-01/10-network-nat-wan.png)
![I/O controller](images/01-fw-01/11-io-controller.png)
![Disk type](images/01-fw-01/12-disk-type.png)
![New disk](images/01-fw-01/13-create-disk.png)
![Disk size](images/01-fw-01/14-disk-size.png)
![Summary](images/01-fw-01/15-ready-customize.png)
</details>

---

## 3. Customize the hardware

1. **CD/DVD**: select **Use ISO image file** and choose the extracted OPNsense ISO.
2. Click **Add > Network Adapter** five times.
3. Set each adapter to **Custom** with the network below. The order matters, it decides which interface is which inside OPNsense.

   | Adapter | Network | Role |
   |---|---|---|
   | Network Adapter | NAT | WAN |
   | Network Adapter 2 | VMnet2 | LAN (Management) |
   | Network Adapter 3 | VMnet3 | Users |
   | Network Adapter 4 | VMnet4 | Servers |
   | Network Adapter 5 | VMnet5 | SOC |
   | Network Adapter 6 | VMnet7 | DMZ |

4. Remove **Sound Card**, **USB Controller** and **Printer**. A firewall doesn't need them.
5. Click **Close**, then **Finish**. Do not power on the VM yet.

> [!WARNING]
> New adapters are created as **NAT** by default. If you skip step 3, every interface ends up on the WAN. Check the Summary column: only the first adapter should say NAT.

![Final adapter list](images/01-fw-01/20-adapters-final.png)

<details>
<summary>Screenshots: adding and configuring adapters</summary>

![ISO attached](images/01-fw-01/16-cd-iso.png)
![Add network adapter](images/01-fw-01/17-add-network-adapter.png)
![New adapters default to NAT](images/01-fw-01/18-adapters-default-nat.png)
![Adapter set to Custom VMnet](images/01-fw-01/19-adapter-custom-vmnet.png)
</details>

### Record the MAC addresses

Open **Edit virtual machine settings > Network Adapter > Advanced** for each adapter and write down its MAC address. OPNsense names interfaces `em0`, `em1`... and the MAC address is the only reliable way to know which VMware adapter each name belongs to.

![MAC address](images/01-fw-01/21-mac-address.png)

Values from this build (yours will be different):

| Adapter | Network | Role | MAC | OPNsense |
|---|---|---|---|---|
| 1 | NAT | WAN | 00:50:56:2F:A4:96 | em0 |
| 2 | VMnet2 | LAN (Management) | 00:50:56:22:D8:53 | em1 |
| 3 | VMnet3 | Users | 00:50:56:31:74:FD | em2 |
| 4 | VMnet4 | Servers | 00:50:56:21:E6:61 | em3 |
| 5 | VMnet5 | SOC | 00:50:56:3A:26:8E | em4 |
| 6 | VMnet7 | DMZ | 00:50:56:28:8A:A8 | em5 |

The last column is filled in during step 5.

---

## 4. Install OPNsense

1. Power on the VM. It boots a live system from the ISO. If it asks to assign interfaces during boot, don't press anything and let it continue.
2. At the `login:` prompt, log in as `installer` with password `opnsense`.
3. Keep the default keymap and select **Continue**.
4. Select **Install (UFS)**. UFS needs less memory than ZFS, which is the better choice for a small VM.
5. The installer warns that it found 2048 MB of RAM and recommends 3000 MB. Select **Proceed anyway**. The install works fine with 2 GB.
6. Select the 20 GB disk and confirm that it can be erased.
7. When the copy finishes, select **Root Password** and set a strong password. Store it in a password manager.
8. Select **Complete Install**, then **Reboot now**.
9. While it reboots, open the VM settings, select **CD/DVD** and uncheck **Connected** and **Connect at power on**, so it boots from disk from now on.

<details>
<summary>Screenshots: installer</summary>

![RAM warning](images/01-fw-01/26-ram-warning.png)
![Boot menu](images/01-fw-01/22-boot-menu.png)
![Installer login](images/01-fw-01/23-live-login-installer.png)
![Keymap](images/01-fw-01/24-keymap.png)
![Install UFS](images/01-fw-01/25-install-ufs.png)
![Select disk](images/01-fw-01/27-select-disk.png)
![Confirm erase](images/01-fw-01/28-confirm-erase.png)
![Install progress](images/01-fw-01/29-install-progress.png)
![Root password](images/01-fw-01/30-root-password.png)
![Complete install](images/01-fw-01/31-complete-install.png)
![Reboot](images/01-fw-01/32-reboot.png)
![Disconnect ISO](images/01-fw-01/33-disconnect-iso.png)
</details>

After the first boot from disk, OPNsense uses its own defaults: LAN on `em0` (192.168.1.1) and WAN on `em1`. This doesn't match the lab and is fixed next.

<details>
<summary>Screenshot: first boot</summary>

![First boot](images/01-fw-01/34-first-boot.png)
</details>

---

## 5. Assign the interfaces

1. Log in as `root` with the password you set.
2. Enter **1** (Assign interfaces).
3. Answer **N** to configure LAGGs and **N** to configure VLANs.
4. OPNsense lists every interface with its MAC address. Match each `emX` to your MAC table and fill in the last column.

   ![Valid interfaces](images/01-fw-01/37-valid-interfaces.png)

5. Answer the prompts using your table. In this build:

   ```
   WAN interface         em0
   LAN interface         em1    (Management)
   Optional interface 1  em2    (Users)
   Optional interface 2  em3    (Servers)
   Optional interface 3  em4    (SOC)
   Optional interface 4  em5    (DMZ)
   Optional interface 5  press Enter to finish
   Proceed?              y
   ```

![Assignment summary](images/01-fw-01/39-assignment-summary.png)

<details>
<summary>Screenshots: console steps</summary>

![Console menu](images/01-fw-01/35-console-menu.png)
![LAGG and VLAN](images/01-fw-01/36-lagg-vlan.png)
![Assignment](images/01-fw-01/38-assign-interfaces.png)
</details>

---

## 6. Set the LAN (Management) address

Enter **2** (Set interface IP address), choose **LAN**, and answer:

| Prompt | Answer |
|---|---|
| Configure IPv4 address via DHCP? | N |
| New LAN IPv4 address | `10.77.10.1` |
| Subnet bit count | `24` |
| Upstream gateway | Enter (none, LAN has no gateway) |
| Configure IPv6 via WAN tracking? | N |
| Configure IPv6 via DHCP6? | N |
| New LAN IPv6 address | Enter (none) |
| Enable the DHCP server on LAN? | N (MGMT-01 uses a static address) |
| Change the web GUI protocol to HTTP? | N |
| Generate a new self-signed certificate? | N |
| Restore web GUI access defaults? | N |

<details>
<summary>Screenshots: LAN address</summary>

![Select LAN](images/01-fw-01/40-set-ip-select-lan.png)
![IPv4](images/01-fw-01/41-lan-ipv4.png)
![IPv6, DHCP and GUI options](images/01-fw-01/42-lan-ipv6-dhcp-gui.png)
</details>

---

## 7. Verify

The console should now show:

```
LAN  (em1) -> v4: 10.77.10.1/24
OPT1 (em2) ->
OPT2 (em3) ->
OPT3 (em4) ->
OPT4 (em5) ->
WAN  (em0) -> v4/DHCP4: 192.168.208.x/24
```

![Console after setup](images/01-fw-01/43-final-console.png)

- **LAN** has `10.77.10.1/24`.
- **WAN** has an address from the VMnet8 subnet.
- **OPT1 to OPT4** have no address yet. They are named and configured from the web GUI.
- Enter **7** (Ping host) and ping `8.8.8.8` to confirm the WAN reaches the internet.

Write down the **HTTPS SHA256** fingerprint shown above the menu. On the first login from MGMT-01, compare it with the certificate the browser shows. If they match, you are talking to FW-01 and not to something else on the network.

Now build [MGMT-01](02-mgmt-01.md), then come back for part 2.

---

---

# Part 2 - Web GUI

Everything below is done from Firefox on MGMT-01 at `https://10.77.10.1`.

## 8. Setup wizard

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

![WAN settings](images/01-fw-01/45-wizard-wan.png)
</details>

![Deployment type](images/01-fw-01/46-wizard-deployment.png)

When it is done, the top bar shows `root@fw-01.corp.itqan.test`.

<details>
<summary>Screenshots: wizard</summary>

![Domain in the top bar](images/01-fw-01/63-header-domain-fixed.png)
![Welcome](images/01-fw-01/44-wizard-welcome.png)
![Password](images/01-fw-01/47-wizard-password.png)
![Apply](images/01-fw-01/48-wizard-apply.png)
![Finished](images/01-fw-01/49-wizard-finished.png)
</details>

## 9. Name and address the internal interfaces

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

![Interface description](images/01-fw-01/50-opt-description.png)
</details>

![IPv4 /24](images/01-fw-01/51-opt-ipv4.png)

<details>
<summary>Screenshots: apply and MGMT description</summary>

![Apply changes](images/01-fw-01/52-opt-apply-changes.png)
![LAN renamed to MGMT](images/01-fw-01/53-lan-mgmt-description.png)
</details>

### Verify

**Interfaces > Overview** shows all six interfaces up with their addresses:

![Interfaces overview](images/01-fw-01/62-overview-final.png)

New interfaces have no firewall rules, so they block all traffic for now. Rules are added network by network as machines are built.

## 10. Restrict the web GUI to the Management network

**System > Settings > Administration > Listen Interfaces**: select **MGMT** only, confirm the warning with **I know what I am doing**, then **Save**.

The login page is now only served on 10.77.10.1. Even a machine on the Users network can't reach it.

![Listen interfaces](images/01-fw-01/55-listen-interfaces-warning.png)

<details>
<summary>Screenshots: administration settings</summary>

![Administration](images/01-fw-01/54-admin-settings.png)
![Listen interfaces set to MGMT](images/01-fw-01/56-listen-interfaces-mgmt.png)
</details>

Refresh the page afterwards. If it no longer loads, open the console, choose **8) Shell** and run `configctl webgui restart`.

## 11. Update

**System > Firmware > Status > Check for updates**, then **Update** and reboot when asked. The version should end up on the latest 26.7.x.

<details>
<summary>Screenshots: update list</summary>

![Firmware status](images/01-fw-01/57-firmware-status.png)
![Updates](images/01-fw-01/58-firmware-updates.png)
</details>

## 12. Back up the configuration

**System > Configuration > Backups > Download configuration** saves the whole firewall configuration as one XML file.

A VM snapshot is not a backup: it lives on the same disk as the VM and is lost with it. The XML file is small, survives a lost disk and can be restored on a fresh install or a newer version. OPNsense also keeps its own history of every change under **System > Configuration > History**.

> [!CAUTION]
> The XML contains the root password hash and certificate keys. Keep it outside the lab disk and never commit it to this repository.

## 13. Snapshot

1. Shut FW-01 down cleanly: **Power > Power Off** in the GUI or **5** on the console.
2. In VMware: **Snapshot > Take Snapshot**
   - Name: `FW-01-base`
   - Description: `Clean install, interfaces configured, updated`

A snapshot of a powered-off VM doesn't include memory, so it is smaller and faster.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| All interfaces are on the WAN | New adapters default to NAT in VMware | Set adapters 2 to 6 to Custom > VMnetX |
| Installer warns about less than 3000 MB RAM | It recommends more memory for the live installer | Select Proceed anyway, 2 GB is enough |
| LAN is on em0 and WAN on em1 after install | OPNsense default assignment | Reassign with option 1 using the MAC table |
| Interfaces are called `em` instead of `vmx` | VMware gives FreeBSD guests Intel e1000 adapters | Nothing to fix, names differ only |
| VM boots into the installer again | ISO still connected | Uncheck Connected and Connect at power on for the CD/DVD |
| Top bar shows `crop.itqan.test` | Typo in the wizard domain | Run the wizard again and correct the domain |
| DHCP server running on the Management network | Configure DHCP server was checked on the LAN tab | Run the wizard again and uncheck it |
| Internal interfaces show no IPv4 in Overview | Saved without Apply changes, or prefix left at /32 | Open each interface, set /24, Save, Apply changes |
| VM files created directly in the `VMs` folder | Location field pointed at `VMs` instead of `VMs\FW-01` | Power off, move the files into `VMs\FW-01`, open the `.vmx` and answer **I Moved It** |

> [!TIP]
> When VMware asks whether a VM was moved or copied, always answer **I Moved It**. "I Copied It" generates new MAC addresses, and the interface mapping in step 5 would no longer match.

<details>
<summary>Screenshots: the mistakes</summary>

Domain typo in the wizard:

![Domain typo](images/01-fw-01/59-typo-domain.png)

DHCP server left enabled on the LAN tab:

![DHCP enabled on LAN](images/01-fw-01/60-wizard-lan-dhcp-enabled.png)

Interfaces without addresses before Apply changes:

![Overview without addresses](images/01-fw-01/61-overview-no-ip.png)
</details>

