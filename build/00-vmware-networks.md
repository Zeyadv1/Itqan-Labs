# 00 - VMware Virtual Networks

Every lab network is a separate VMware virtual network. FW-01 (OPNsense) connects them and decides what traffic is allowed between them. None of these networks is connected to the host, so nothing in the lab can reach your PC over the network.

## Requirements

- VMware Workstation Pro 17.5 or later
- Administrator rights on the host

## Network plan

| VMnet | Network | Subnet | Used by |
|---|---|---|---|
| VMnet2 | Management | 10.77.10.0/24 | MGMT-01 (admin workstation) |
| VMnet3 | Users | 10.77.20.0/24 | Employee workstations |
| VMnet4 | Servers | 10.77.30.0/24 | DC-01, APP-01 |
| VMnet5 | SOC | 10.77.40.0/24 | Wazuh, DFIR-IRIS, analyst |
| VMnet7 | DMZ | 10.77.60.0/24 | Public website and mail |
| VMnet8 | WAN (NAT) | assigned by VMware | Internet access for FW-01 |

## Steps

1. Open **Edit > Virtual Network Editor** and click **Change Settings**.
2. Click **Add Network**, choose **VMnet2**, then set:
   - Type: **Host-only**
   - **Connect a host virtual adapter to this network**: unchecked
   - **Use local DHCP service**: unchecked
   - Subnet IP: `10.77.10.0`, Subnet mask: `255.255.255.0`
3. Repeat step 2 for VMnet3, VMnet4, VMnet5 and VMnet7 with the subnets from the table.
4. Select **VMnet1** and click **Remove Network**.
5. Leave **VMnet8 (NAT)** unchanged and note its subnet. It becomes the WAN of FW-01.
6. Click **Apply**, then **OK**.

> [!NOTE]
> DHCP is disabled on every lab network because OPNsense will handle addressing, not VMware.

> [!IMPORTANT]
> VMnet1 is VMware's default host-only network and it is connected to the host. If you ever pick the **Host-only** preset on a VM, it lands on VMnet1, next to your PC. Removing it avoids that mistake. From now on, always attach VMs with **Custom > VMnetX**.

## Verify

![Virtual Network Editor](images/00-vmware-networks/01-virtual-network-editor.png)

- VMnet2 to VMnet7 show type **Custom**, no host connection and no DHCP. VMware labels a host-only network as Custom once the host adapter is removed.
- VMnet8 shows NAT with its subnet (`192.168.208.0` in this lab, it may differ on yours).
- In Windows **Control Panel > Network Connections**, there is no adapter for VMnet2, 3, 4, 5 or 7.

Next: [01 - FW-01, Part 1: Install and Console](01-fw-01-console.md)
