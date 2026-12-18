# 03 - Ubuntu Server Template

TPL-UBUNTU-2404 is a prepared Ubuntu Server install that every Linux server in the lab is cloned from: APP-01, DMZ-01, WAZUH-01 and SOC-01.

| Setting | Value |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS |
| vCPU / RAM / Disk | 2 / 2 GB / 50 GB (thin, grows as used) |
| Network during build | NAT, disconnected once the template is done |
| Snapshot | `template-base` |

## Why a template

Installing Ubuntu takes about 20 minutes and is the same every time. Instead of repeating it four times, it is installed, updated and prepared once, then cloned.

- **Fast.** A new server is ready in about a minute.
- **Consistent.** Every server starts from the same patched base with the same tools.
- **Small.** The clones are **linked clones**: they share the template's disk and store only what changes, so four servers don't take four full disks.
- **Easy to reset.** A broken server can be deleted and cloned again instead of repaired.

Two things make this work safely:

1. The template is **generalized** before cloning, so each clone gets its own machine ID and its own SSH host keys. Without it, every server would look identical on the network.
2. The template is put in **template mode**, so it can't be edited or have its snapshot deleted by mistake. Linked clones depend on it: if the template breaks, every clone breaks.

> [!IMPORTANT]
> Every clone inherits the user account and password created during this install. Write them down: you will log in to every Linux server with them until SSH keys are set up.

---

## 1. Download and verify the ISO

From https://ubuntu.com/download/server, download **Ubuntu Server 24.04 LTS** (listed under previous LTS releases) and `SHA256SUMS`, then verify the hash with `certutil` as in the previous guides.

24.04 is used instead of the newer 26.04 because Wazuh and DFIR-IRIS document and test against it.

<details>
<summary>Screenshot: download page</summary>

![Download page](images/03-tpl-ubuntu/01-download-page.png)
</details>

---

## 2. Create the VM

Same wizard as [MGMT-01](02-mgmt-01.md#2-create-the-vm), with these values:

| Wizard screen | Setting |
|---|---|
| Guest OS | Linux > Ubuntu 64-bit |
| Name / Location | `TPL-UBUNTU-2404`, in `<lab folder>\VMs\Templates\TPL-UBUNTU-2404` |
| Processors / Memory | 2 vCPU / 2048 MB (each clone gets its own values later) |
| Disk | 50 GB, single file |
| Network | **NAT** |
| Remove | Sound Card, Printer |

**Why 50 GB:** WAZUH-01 is cloned from this template and stores a lot of logs. VMware disks grow only as data is written, so the 50 GB cost nothing up front.

**Why NAT:** the template needs internet access for updates. The internal lab networks block everything until firewall rules are added, and the template isn't part of the lab, so it uses VMware NAT directly while it is being built.

![Name and location](images/03-tpl-ubuntu/02-name-location.png)
![50 GB disk](images/03-tpl-ubuntu/03-disk-50gb.png)

<details>
<summary>Screenshot: hardware</summary>

![Hardware](images/03-tpl-ubuntu/04-hardware-nat.png)
</details>

---

## 3. Install Ubuntu Server

| Installer screen | Choice |
|---|---|
| Language / Keyboard | English (US) |
| Type of installation | **Ubuntu Server** (not minimized) |
| Network | DHCP (address from NAT) |
| Proxy | empty |
| Mirror | default |
| Storage | Use an entire disk, **Set up this disk as an LVM group** |
| Profile | your name, server name `tpl-ubuntu`, username, strong password |
| Ubuntu Pro | Skip for now |
| SSH | **Install OpenSSH server** |
| Featured snaps | none |

- **LVM** (Logical Volume Manager) lets the root filesystem grow later without reinstalling, in case WAZUH-01 needs more space.
- **OpenSSH server** lets every clone be managed from MGMT-01 over SSH instead of the VMware console.
- **No SSH key imported.** The key that matters belongs to MGMT-01, which manages the servers. It is added to each server after cloning.

### Fix the storage layout

> [!WARNING]
> By default the installer gives the root volume only half of the disk. In this build `/` was **24 GB out of 48 GB**, with the other 24 GB left as free space.

1. Under **USED DEVICES**, select `ubuntu-lv` and choose **Edit**.
2. Set **Size** to the maximum shown (`47.996G` here) and **Save**.
3. `/` in **FILE SYSTEM SUMMARY** now shows about 48 GB and the free space is gone.

![Default layout, half the disk](images/03-tpl-ubuntu/13-storage-default-half.png)
![Fixed layout](images/03-tpl-ubuntu/16-storage-fixed.png)

<details>
<summary>Screenshots: installer</summary>

![GRUB](images/03-tpl-ubuntu/05-grub.png)
![Language](images/03-tpl-ubuntu/06-language.png)
![Keyboard](images/03-tpl-ubuntu/07-keyboard.png)
![Install type](images/03-tpl-ubuntu/08-install-type.png)
![Network](images/03-tpl-ubuntu/09-network-dhcp.png)
![Proxy](images/03-tpl-ubuntu/10-proxy.png)
![Mirror](images/03-tpl-ubuntu/11-mirror.png)
![Guided storage](images/03-tpl-ubuntu/12-guided-storage.png)
![Edit ubuntu-lv](images/03-tpl-ubuntu/14-edit-ubuntu-lv.png)
![Resize to max](images/03-tpl-ubuntu/15-resize-to-max.png)
![Confirm](images/03-tpl-ubuntu/17-confirm-destructive.png)
![Profile](images/03-tpl-ubuntu/18-profile.png)
![Ubuntu Pro](images/03-tpl-ubuntu/19-ubuntu-pro-skip.png)
![SSH](images/03-tpl-ubuntu/20-ssh.png)
![Snaps](images/03-tpl-ubuntu/21-snaps.png)
![Installing](images/03-tpl-ubuntu/22-installing.png)
![Complete](images/03-tpl-ubuntu/23-install-complete.png)
![Disconnect ISO](images/03-tpl-ubuntu/24-disconnect-iso.png)
</details>

After **Reboot Now**, disconnect the ISO (uncheck **Connected** and **Connect at power on** on the CD/DVD).

---

## 4. Connect over SSH (to copy and paste commands)

The Ubuntu Server console in VMware has no copy and paste. The easiest way to run the next steps is an SSH session from the host, where pasting works.

The template is on VMware NAT, which the host is also connected to, so the host can reach it directly.

1. On the template, get its address:

   ```bash
   ip -br addr
   ```

   It is on `ens33`, in `192.168.208.0/24`.

2. On the host, in PowerShell (Windows includes an SSH client):

   ```powershell
   ssh <username>@192.168.208.x
   ```

   Answer `yes` to the fingerprint question and enter the password.

This is only for building the template. Lab machines are never on the NAT network and are managed from MGMT-01.

---

## 5. Check disk and time

```bash
df -h /
sudo timedatectl set-timezone Asia/Riyadh
timedatectl
```

- `df -h /` shows about **47G**, confirming the storage fix.
- `timedatectl` shows `Asia/Riyadh` and `System clock synchronized: yes`.

![Disk size](images/03-tpl-ubuntu/26-df-check.png)

<details>
<summary>Screenshots: first login and timezone</summary>

![First login](images/03-tpl-ubuntu/25-first-login.png)
![Timezone](images/03-tpl-ubuntu/27-timezone.png)
</details>

---

## 6. Updates and base tools

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y open-vm-tools curl htop
```

| Tool | Why it's here |
|---|---|
| open-vm-tools | VMware integration: clean shutdown from VMware, VMware shows the VM's IP address |
| curl | Downloads files and install scripts from the command line (Wazuh is installed this way) |
| htop | Live view of CPU and memory, to see when a server needs more resources |

<details>
<summary>Screenshot: updates</summary>

![apt](images/03-tpl-ubuntu/28-apt-tools.png)
</details>

---

## 7. Regenerate SSH host keys on every clone

Each SSH server has its own host key, its fingerprint on the network. If all clones kept the template's keys, they would be indistinguishable, and one server could impersonate another. This small service creates new keys on first boot whenever none exist:

```bash
sudo tee /etc/systemd/system/regen-ssh-keys.service > /dev/null <<'EOF'
[Unit]
Description=Regenerate SSH host keys if missing
Before=ssh.service ssh.socket
ConditionPathExistsGlob=!/etc/ssh/ssh_host_*_key

[Service]
Type=oneshot
ExecStart=/usr/bin/ssh-keygen -A

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable regen-ssh-keys.service
```

![Service created and enabled](images/03-tpl-ubuntu/29-regen-service-ssh.png)

---

## 8. Generalize and shut down

```bash
sudo rm -f /etc/ssh/ssh_host_*
sudo truncate -s 0 /etc/machine-id
sudo apt clean
history -c
sudo shutdown now
```

| Command | What it does |
|---|---|
| `rm /etc/ssh/ssh_host_*` | Removes the template's SSH host keys, each clone generates its own |
| `truncate /etc/machine-id` | Empties the machine ID, each clone generates a new one on first boot. Clones sharing an ID can get the same DHCP address |
| `apt clean` | Deletes cached update packages, keeps the template small |
| `history -c` | Clears the shell history |

The SSH session closes when the VM shuts down. That is expected.

![Generalize and shutdown](images/03-tpl-ubuntu/30-generalize-shutdown.png)

> [!CAUTION]
> Don't boot the template again after this step, or it regenerates its ID and keys. To update it later: boot it, update, repeat step 8, then take a new snapshot.

---

## 9. Turn it into a template

With the VM powered off:

1. **Network Adapter**: uncheck **Connect at power on**. Each clone gets its own network.
2. **CD/DVD**: disconnected.
3. **Snapshot > Take Snapshot**: name `template-base`, description `Ubuntu 24.04.5, updated, generalized`. Linked clones are created from a snapshot, so this is required.
4. **Options > Advanced**: check **Enable Template mode (to be used for cloning)**.

![Network disconnected](images/03-tpl-ubuntu/31-nic-disconnected.png)
![Snapshot](images/03-tpl-ubuntu/32-snapshot.png)
![Template mode](images/03-tpl-ubuntu/33-template-mode.png)

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Root volume is half the disk | Ubuntu installer default for LVM | Edit `ubuntu-lv` and set it to the maximum size |
| Can't paste commands in the VMware console | The server console has no clipboard | SSH from the host while the template is on NAT |
| `Login incorrect` on first login | Wrong username or password typed | Use the username from the Profile screen, not the display name |
| SSH refused after generalizing | Host keys were already deleted | Run `sudo ssh-keygen -A` on the console, connect, generalize again at the end |
