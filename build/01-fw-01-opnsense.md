# 01 - FW-01 (OPNsense)

FW-01 is the lab firewall. It connects the WAN to the five internal networks and acts as the gateway (`.1`) on each of them. All traffic between networks goes through it, which is what lets Wazuh see firewall logs later and lets me control exactly what each network can reach.

| Setting | Value |
|---|---|
| OS | OPNsense 26.7 (amd64) |
| vCPU / RAM / Disk | 2 / 2 GB / 20 GB |
| Interfaces | 6 (WAN + 5 internal) |
| Web GUI | https://10.77.10.1 (Management network only) |

## 1. Download and verify the image

From https://opnsense.org/download/ I selected **amd64**, image type **dvd** (ISO installer) and a nearby mirror, then downloaded `OPNsense-26.7-dvd-amd64.iso.bz2` and `OPNsense-26.7-checksums-amd64.sha256` from the same mirror.

![Download page](images/01-fw-01/01-download-page.png)

Checked the hash before using the image:

```powershell
certutil -hashfile OPNsense-26.7-dvd-amd64.iso.bz2 SHA256
```

The result `95cafedda6d5b22ce832e249dc2309110fbee19f813ad78cf28bb3d387186bfb` matched the `dvd-amd64.iso.bz2` entry in the checksum file.

![SHA256 check](images/01-fw-01/02-sha256-verify.png)

VMware can't boot a `.bz2` file, so I extracted the ISO with 7-Zip and moved it to my ISO folder.

## 2. Create the VM

**File > New Virtual Machine**:

| Screen | Choice |
|---|---|
| Configuration | Custom (advanced) |
| Hardware compatibility | Workstation 17.5 or later |
| Install from | I will install the operating system later |
| Guest OS | Other > FreeBSD 14 64-bit |
| Name | FW-01, stored on the lab SSD |
| Processors | 2 vCPU |
| Memory | 2048 MB |
| Network | NAT (adapter 1, becomes the WAN) |
| I/O controller / disk type | defaults (LSI Logic, SCSI) |
| Disk | new, 20 GB, single file |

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

## 3. Hardware

Before finishing the wizard I opened **Customize Hardware**:

- attached the OPNsense ISO to the CD/DVD drive
- added five more network adapters
- removed the sound card, USB controller and printer (not needed on a firewall)

![ISO attached](images/01-fw-01/16-cd-iso.png)
![Adding a network adapter](images/01-fw-01/17-add-network-adapter.png)

VMware creates new adapters as NAT by default, so each one had to be switched to its own VMnet:

![New adapters on NAT](images/01-fw-01/18-adapters-default-nat.png)
![Adapter set to a custom VMnet](images/01-fw-01/19-adapter-custom-vmnet.png)
![Final adapter list](images/01-fw-01/20-adapters-final.png)

I recorded the MAC address of every adapter (**Network Adapter > Advanced**) so I could match them to the interface names inside OPNsense.

![MAC address](images/01-fw-01/21-mac-address.png)

| Adapter | VMnet | Role | MAC | OPNsense |
|---|---|---|---|---|
| 1 | NAT | WAN | 00:50:56:2F:A4:96 | em0 |
| 2 | VMnet2 | LAN (Management) | 00:50:56:22:D8:53 | em1 |
| 3 | VMnet3 | Users | 00:50:56:31:74:FD | em2 |
| 4 | VMnet4 | Servers | 00:50:56:21:E6:61 | em3 |
| 5 | VMnet5 | SOC | 00:50:56:3A:26:8E | em4 |
| 6 | VMnet7 | DMZ | 00:50:56:28:8A:A8 | em5 |

## 4. Installation

The ISO boots into a live system. I skipped the interface assignment prompt during boot and logged in as `installer` / `opnsense`.

![Boot menu](images/01-fw-01/22-boot-menu.png)
![Installer login](images/01-fw-01/23-live-login-installer.png)

Kept the default keymap and chose **Install (UFS)**. UFS needs less memory than ZFS, which makes more sense for a small VM.

![Keymap](images/01-fw-01/24-keymap.png)
![Install UFS](images/01-fw-01/25-install-ufs.png)

The installer warned that it found 2048 MB of RAM and recommends 3000 MB. I chose **Proceed anyway** and the install finished without problems.

![RAM warning](images/01-fw-01/26-ram-warning.png)

Selected the 20 GB disk and confirmed the wipe.

![Select disk](images/01-fw-01/27-select-disk.png)
![Confirm](images/01-fw-01/28-confirm-erase.png)
![Progress](images/01-fw-01/29-install-progress.png)

Set the root password (kept in my password manager), then **Complete Install > Reboot**.

![Root password](images/01-fw-01/30-root-password.png)
![Complete install](images/01-fw-01/31-complete-install.png)
![Reboot](images/01-fw-01/32-reboot.png)

During the reboot I disconnected the ISO from the VM settings so it boots from disk from now on.

![Disconnect ISO](images/01-fw-01/33-disconnect-iso.png)

On first boot OPNsense used its own defaults: LAN on `em0` with 192.168.1.1 and WAN on `em1`. That doesn't match my layout, so I reassigned everything from the console.

![First boot](images/01-fw-01/34-first-boot.png)

## 5. Interface assignment

Logged in as `root`, chose **1) Assign interfaces** and answered **N** to LAGGs and VLANs.

![Console menu](images/01-fw-01/35-console-menu.png)
![LAGG and VLAN](images/01-fw-01/36-lagg-vlan.png)

The list of valid interfaces shows each MAC address, which I checked against my table before assigning anything.

![Valid interfaces](images/01-fw-01/37-valid-interfaces.png)

```
WAN  -> em0
LAN  -> em1   (Management)
OPT1 -> em2   (Users)
OPT2 -> em3   (Servers)
OPT3 -> em4   (SOC)
OPT4 -> em5   (DMZ)
```

![Assignment](images/01-fw-01/38-assign-interfaces.png)
![Summary](images/01-fw-01/39-assignment-summary.png)

## 6. LAN address

**2) Set interface IP address > LAN**:

```
IPv4 via DHCP                     N
IPv4 address                      10.77.10.1/24
Upstream gateway                  none
IPv6                              none
DHCP server on LAN                N   (MGMT-01 uses a static IP)
Switch GUI to HTTP                N
New self-signed certificate       N
Restore GUI defaults              N
```

![Select LAN](images/01-fw-01/40-set-ip-select-lan.png)
![IPv4](images/01-fw-01/41-lan-ipv4.png)
![Remaining options](images/01-fw-01/42-lan-ipv6-dhcp-gui.png)

## Result

```
LAN  (em1) -> v4: 10.77.10.1/24
OPT1 (em2) ->
OPT2 (em3) ->
OPT3 (em4) ->
OPT4 (em5) ->
WAN  (em0) -> v4/DHCP4: 192.168.208.133/24
```

![Console after setup](images/01-fw-01/43-final-console.png)

The WAN got an address from VMware NAT and the Management interface is up. The OPT interfaces get their names and addresses from the web GUI.

Web GUI certificate fingerprint, to compare on first login from MGMT-01:

```
SHA256 3D 77 F7 96 C5 1B C4 DF 3D 22 18 40 9F 7F D4 4B
       7B 20 BF EE 75 53 84 4B 40 EC F8 DD 1E 48 44 60
```

## Problems I ran into

| Problem | What I did |
|---|---|
| New network adapters defaulted to NAT | Switched each one to Custom > VMnetX before the first boot |
| Installer warned about RAM below 3000 MB | Proceeded anyway, the install works fine with 2 GB |
| OPNsense put LAN on em0 and WAN on em1 | Reassigned from the console using the MAC table |
| Interfaces show up as `em` instead of `vmx` | Normal for the FreeBSD guest type, VMware gives it Intel e1000 adapters |

## Still to do

- Build MGMT-01 and log in to the web GUI
- Initial wizard: hostname, domain `corp.nexora.test`, timezone, WAN settings
- Name and address the OPT interfaces
- Limit the GUI to the Management interface
- Update to the latest 26.7.x and take a `FW-01-base` snapshot
