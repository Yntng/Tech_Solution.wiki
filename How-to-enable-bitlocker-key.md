# BitLocker on Reboot Error

## 1. Open PowerShell in Administrator Mode

```powershell
get-tpm

  TPM should be:
        2. TpmPresent: True
        3. TpmReady: True
        4. TpmEnabled: True

2. Make Sure You Unlock the Drive with BitLocker Key
Before enabling auto-unlock, ensure the drive is unlocked using the BitLocker recovery key if required.

3. 🛠 How to Fix on Affected Devices
You can run the following PowerShell command on each affected device to enable auto-unlock for fixed drives:

Powershell command;

## "Enable-BitLockerAutoUnlock -MountPoint "D:"



