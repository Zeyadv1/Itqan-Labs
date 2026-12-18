# 00 - VMware Virtual Networks

Each lab network is its own VMware virtual network. FW-01 routes between them, and none of them is connected to the host.

## Setup

1. Open **Edit > Virtual Network Editor** and click **Change Settings** (needs admin rights).
2. For each network: **Add Network**, select the VMnet number, set it to **Host-only**, then:
   - uncheck **Connect a host virtual adapter to this network**
   - uncheck **Use local DHCP service**
   - set the subnet from the table below with mask `255.255.255.0`
3. Leave VMnet8 (NAT) as it is. It is the lab WAN.
4. Remove VMnet1 (the default host-only network) so a VM can't end up on a network shared with the host by mistake.
5. **Apply**, then **OK**.

| VMnet | Network | Subnet |
|---|---|---|
| VMnet2 | Management | 10.77.10.0/24 |
| VMnet3 | Users | 10.77.20.0/24 |
| VMnet4 | Servers | 10.77.30.0/24 |
| VMnet5 | SOC | 10.77.40.0/24 |
| VMnet7 | DMZ | 10.77.60.0/24 |
| VMnet8 | WAN (NAT) | 192.168.208.0/24 (set by VMware) |

![Virtual Network Editor](images/00-vmware-networks/01-virtual-network-editor.png)

## Checks

- VMnet2 to VMnet7 show type **Custom**, no host connection and no DHCP. "Custom" is how VMware lists a host-only network once the host adapter is removed.
- Windows **Network Connections** shows no adapter for VMnet2, 3, 4, 5 or 7.

## Notes

When attaching a VM to a lab network I always pick **Custom > VMnetX**, never the **Host-only** preset.
