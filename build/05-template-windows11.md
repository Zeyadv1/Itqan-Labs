# 05 - Windows 11 Template

TPL-WIN11 is a prepared Windows 11 Enterprise install that the Windows workstations are cloned from: WIN-EMP-01, WIN-EMP-02 and ANALYST-01. The idea is the same as the [Ubuntu template](04-template-ubuntu.md#why-a-template): install, update and generalize once, then clone it for every new workstation.

| Setting | Value |
|---|---|
| OS | Windows 11 Enterprise Evaluation (fully updated) |
| vCPU / RAM / Disk | 2 / 4 GB / 64 GB (thin) |
| Firmware | UEFI, Secure Boot, virtual TPM |
| Local admin | `labadmin` |
| Network during build | NAT, disconnected once the template is done |
| Snapshot | `template-base` |

**Before you start:** nothing from the lab networks is needed. Like the Ubuntu template, it is built on VMware NAT.

## Why Enterprise Evaluation

- **Licensed for lab use.** The evaluation is free, fully featured and meant for testing.
- **Same edition companies use.** It includes features that Pro lacks, such as **Credential Guard** (protects credentials in memory against tools like Mimikatz) and full **AppLocker** (controls which programs may run). Both are useful for attack and defense scenarios later.
- **90 days per machine.** `slmgr /rearm` extends it, and since every workstation is cloned from the template, an expired one can simply be recreated.

> [!IMPORTANT]
> Every clone inherits the `labadmin` account and password. Write them down. Employees will later log in with domain accounts from DC-01, not with this account.

---

## 1. Download and verify the ISO

From the [Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise), register and download **ISO - Enterprise download, 64-bit edition** under **English (United States)**. Don't use the LTSC edition: it is meant for fixed-purpose devices and lacks components normal workstations have.

Compare the SHA256 listed on the download page with:

```powershell
certutil -hashfile <file>.iso SHA256
```

<details>
<summary>Screenshots: Evaluation Center</summary>

![Evaluation Center](images/05-tpl-win11/01-eval-center.png)
![Registration](images/05-tpl-win11/02-register.png)
![Download selection](images/05-tpl-win11/03-download-select.png)
</details>

---

## 2. Create the VM

**File > New Virtual Machine > Custom**:

| Wizard screen | Setting |
|---|---|
| Guest OS installation | I will install the operating system later |
| Guest OS | Microsoft Windows > Windows 11 x64 |
| Name / Location | `TPL-WIN11`, in `<lab folder>\VMs\Templates\TPL-WIN11` |
| Encryption | **Only the files needed to support a TPM are encrypted**, with a password |
| Firmware | UEFI, Secure Boot |
| Processors / Memory | 2 vCPU / 4096 MB |
| Disk | NVMe, 64 GB, single file |

- **Why encryption:** Windows 11 requires a TPM, a security chip that stores keys for features like BitLocker and Windows Hello. VMware can only add a virtual TPM if part of the VM is encrypted. Encrypting only the TPM files keeps the disk itself unencrypted and fast. Save the encryption password with your other passwords.
- **Why 64 GB:** it is the Windows 11 minimum. The disk only grows as data is written.

In **Customize Hardware**: attach the ISO, keep the network adapter on **NAT** but uncheck **Connect at power on**, and remove the sound card and printer.

**Why install offline:** with a network connection, setup pushes for a Microsoft account. Without one, it creates a local account directly, which is what a lab template needs.

![Encryption for the TPM](images/05-tpl-win11/06-encryption-tpm.png)

<details>
<summary>Screenshots: wizard</summary>

![Network not connected at power on](images/05-tpl-win11/13-network-disconnected.png)
![Guest OS](images/05-tpl-win11/04-guest-os.png)
![Name and location](images/05-tpl-win11/05-name-location.png)
![UEFI and Secure Boot](images/05-tpl-win11/07-uefi-secure-boot.png)
![Processors](images/05-tpl-win11/08-processors.png)
![Memory](images/05-tpl-win11/09-memory.png)
![NVMe disk](images/05-tpl-win11/10-disk-nvme.png)
![64 GB](images/05-tpl-win11/11-disk-64gb.png)
![Hardware with ISO](images/05-tpl-win11/12-hardware-iso.png)
</details>

> [!NOTE]
> **16 GB hosts:** keep 4 GB for the template (Windows 11 minimum). Only run one Windows clone at a time.

---

## 3. Install Windows

Power on and click inside the VM window, then press a key as soon as **Press any key to boot from CD or DVD** appears.

| Setup screen | Choice |
|---|---|
| Language to install | English (United States) |
| Time and currency format | Arabic (Saudi Arabia) |
| Keyboard | US |
| Setup option | Install Windows 11, accept that everything is deleted |
| Disk | the 64 GB disk |

**Why the Saudi region:** Itqan is a Saudi company, so its machines use the local region and Riyadh time. Every machine in the lab, including the firewall and the Linux servers, runs on the same time zone, so events from different machines line up when they are compared in Wazuh or during an investigation. Windows stores log timestamps in UTC internally and displays them in local time, so a consistent time zone across the lab is what matters.


When the first part of setup finishes and the VM restarts, **disconnect the ISO** (VMware status bar > CD/DVD > Disconnect) so it continues from the disk instead of starting setup again.

<details>
<summary>Screenshots: setup</summary>

![Language and region](images/05-tpl-win11/14-language-region.png)
![Keyboard](images/05-tpl-win11/15-keyboard.png)
![Setup option](images/05-tpl-win11/16-setup-option.png)
![Disk](images/05-tpl-win11/17-select-disk.png)
![Ready to install](images/05-tpl-win11/18-ready-to-install.png)
</details>

### First-run setup (OOBE)

| Screen | Choice |
|---|---|
| Country or region | Saudi Arabia |
| Keyboard | US, skip the second layout |
| Network | **I don't have internet** |
| Name | `labadmin` |
| Password and security questions | strong password, write the answers down |
| Privacy settings | all **No** / **Required only** |

Turning the privacy options off reduces background traffic to Microsoft and keeps the logs cleaner. Less noise makes investigations easier later.

<details>
<summary>Screenshots: OOBE</summary>

![No internet](images/05-tpl-win11/20-no-internet.png)
![Privacy settings](images/05-tpl-win11/22-privacy.png)
![Country](images/05-tpl-win11/19-country.png)
![Account name](images/05-tpl-win11/21-account-name.png)
</details>

---

## 4. VMware Tools

**VM > Install VMware Tools**, open the DVD drive inside Windows, run `setup64.exe`, choose **Typical** and reboot.

VMware Tools adds the VMware drivers for display, network and disk (Windows runs noticeably faster with them), plus copy and paste, window resizing and time sync.

<details>
<summary>Screenshots: VMware Tools setup</summary>

![Install VMware Tools](images/05-tpl-win11/23-install-vmware-tools.png)
![Typical](images/05-tpl-win11/24-tools-typical.png)
![Finished](images/05-tpl-win11/25-tools-finished.png)
</details>

---

## 5. Network, time and updates

1. VM settings > Network Adapter: check **Connected** (NAT).
2. **Settings > Time & language > Date & time**: time zone **(UTC+03:00) Kuwait, Riyadh**, then **Sync now**.
3. **Settings > Windows Update**: install everything, restart, and check again until it says **You're up to date** with no restart pending. A half-finished update is what blocked Sysprep in this build (see [Troubleshooting](#troubleshooting-sysprep)).

Updating the template once means every clone starts patched, instead of each one spending an hour on updates after it is created.

<details>
<summary>Screenshot: time sync</summary>

![Time sync](images/05-tpl-win11/27-time-sync.png)
</details>

![Up to date](images/05-tpl-win11/31-up-to-date.png)

<details>
<summary>Screenshots: network and updates</summary>

![Network connected](images/05-tpl-win11/26-network-connected.png)
![Updates available](images/05-tpl-win11/29-updates-available.png)
![Restart required](images/05-tpl-win11/30-restart-required.png)
</details>

---

## 6. Turn off BitLocker and prevent it on clones

Windows 11 can encrypt the disk automatically when it finds a TPM. Sysprep refuses to run on an encrypted disk, and in the lab an encrypted disk also blocks offline disk analysis during DFIR exercises.

Check the status in PowerShell (as administrator):

```powershell
manage-bde -status C:
```

If it shows anything other than **Fully Decrypted**, decrypt it and wait until it shows **Fully Decrypted** and **0.0%**:

```powershell
manage-bde -off C:
manage-bde -status C:
```

Then stop Windows from encrypting the template and every clone automatically:

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\BitLocker" /v PreventDeviceEncryption /t REG_DWORD /d 1 /f
```


---

## 7. Disable reserved storage

Windows keeps about 7 GB of **reserved storage** for updates. While an update operation is holding it, Sysprep refuses to run, and a template doesn't need it anyway.

```powershell
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\ReserveManager" /v ShippedWithReserves /t REG_DWORD /d 0 /f
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\ReserveManager" /v ActiveScenario /t REG_DWORD /d 0 /f
```

Restart, then:

```powershell
DISM /Online /Set-ReservedStorageState /State:Disabled
DISM /Online /Get-ReservedStorageState
```

The last command must show **Reserved storage is disabled**.

---

## 8. Sysprep

Sysprep is the Windows equivalent of generalizing the Ubuntu template. Most importantly it removes the machine **SID**, the unique identifier Active Directory uses to tell computers apart. Clones with the same SID cause problems once they join the domain.

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

| Option | Effect |
|---|---|
| `/generalize` | Removes the SID and machine-specific data, each clone generates its own |
| `/oobe` | Each clone starts with the first-run setup screens, like a new computer |
| `/shutdown` | Powers off when finished |

Success means the VM shuts down by itself after a few minutes, with no error.

<details>
<summary>Screenshot: sysprep running</summary>

![Sysprep running](images/05-tpl-win11/39-sysprep-running.png)
</details>

> [!CAUTION]
> Don't boot the template after Sysprep, or it runs the first-run setup and the generalization is lost.

---

## 9. Turn it into a template

With the VM powered off:

1. **Network Adapter**: uncheck **Connect at power on**.
2. **CD/DVD**: disconnected.
3. **Snapshot > Take Snapshot**: `template-base`, description `Windows 11 Enterprise, VMware Tools, updated, sysprepped`.
4. **Options > Advanced**: check **Use this virtual machine as a linked clone template**.

> [!NOTE]
> Windows clones are **full clones**, not linked clones like the Ubuntu servers. VMware can't create a linked clone of an encrypted VM, and this template is partly encrypted for the virtual TPM. A full clone takes a few minutes and about 25 to 35 GB per workstation. Template mode still protects the template and its snapshot from accidental changes.

<details>
<summary>Screenshots: snapshot, template mode and network</summary>

![Snapshot](images/05-tpl-win11/41-snapshot.png)
![Template mode](images/05-tpl-win11/42-template-mode.png)
![NIC](images/05-tpl-win11/40-nic-disconnected.png)
</details>

---

## Troubleshooting: Sysprep

Sysprep failed twice in this build, for two different reasons. Both are common on Windows 11 templates.

### Problem 1: "Sysprep was not able to validate your Windows installation"

The first run stopped with a validation error.

![Sysprep validation error](images/05-tpl-win11/35-sysprep-validate-error.png)

**Cause:** the disk was encrypted with BitLocker. Windows 11 had turned on device encryption by itself because the VM has a TPM. `manage-bde` showed `Used Space Only Encrypted` at 100%. `Protection Off` looked harmless, but it only means the protection is suspended: the data was still encrypted, and Sysprep doesn't run on an encrypted disk.

![BitLocker encrypted](images/05-tpl-win11/32-bitlocker-encrypted.png)

**Fix:**

1. Decrypted the disk and waited for **Fully Decrypted**, 0.0%:

   ```powershell
   manage-bde -off C:
   manage-bde -status C:
   ```

   ![Decryption progress and result](images/05-tpl-win11/33-bitlocker-decrypting.png)

2. Stopped Windows from encrypting the template and its clones again:

   ```powershell
   reg add "HKLM\SYSTEM\CurrentControlSet\Control\BitLocker" /v PreventDeviceEncryption /t REG_DWORD /d 1 /f
   ```

   ![PreventDeviceEncryption](images/05-tpl-win11/34-prevent-device-encryption.png)

### Problem 2: Sysprep still failed, reserved storage in use

With BitLocker off, Sysprep showed the same validation error again. This time the reason was in its log:

```powershell
Select-String -Path C:\Windows\System32\Sysprep\Panther\setupact.log -Pattern "Error" | Select-Object -Last 10
```

The key line:

```
Audit mode cannot be turned on if reserved storage is in use.
An update or servicing operation may be using reserved storage.
```

![Sysprep log](images/05-tpl-win11/36-sysprep-log-reserved-storage.png)

**Cause:** an update wasn't fully finished. Windows keeps about 7 GB of reserved storage for updates, and while an update operation is pending it holds that space. Sysprep refuses to run until it is released.

**Fix:**

1. Made sure Windows Update was completely done: restarted and checked again until **You're up to date** with no restart pending.
2. Running `DISM /Online /Set-ReservedStorageState /State:Disabled` directly failed with error `0x800f0978` (operation not supported while reserved storage is in use), so the reserve manager was reset in the registry first:

   ```powershell
   reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\ReserveManager" /v ShippedWithReserves /t REG_DWORD /d 0 /f
   reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\ReserveManager" /v ActiveScenario /t REG_DWORD /d 0 /f
   ```

   ![Reserve manager registry](images/05-tpl-win11/37-reserve-manager-registry.png)

3. Ran the DISM command again. This time it succeeded, and the state changed to **disabled**:

   ```powershell
   DISM /Online /Set-ReservedStorageState /State:Disabled
   DISM /Online /Get-ReservedStorageState
   ```

   ![Reserved storage disabled](images/05-tpl-win11/38-reserved-storage-disabled.png)

4. Ran Sysprep again. It completed and shut the VM down.

### Lesson

Before running Sysprep on a Windows 11 template, check three things: Windows Update shows no pending restart, `manage-bde -status C:` shows **Fully Decrypted**, and `DISM /Online /Get-ReservedStorageState` shows **disabled**. If Sysprep still fails, the reason is always in `setupact.log`.

---

Next: [06 - DC-01 (Domain Controller)](06-dc-01.md)
