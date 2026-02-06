## Installing WinSrv2019 Standard Eval (Desktop)
> In this milestone, I configure an AD server which will provide ADDS, DNS, and DHCP services for my local vCenter environment.

* First I created a new VM on my ESXi host with the following specs:
  * Name: `AD01-480`
  * 2 CPU
  * 8GB RAM
  * 60GB Storage (Thin Provision)
  * NET-Adapter_1: (VM Network)
  * CD/ROM: "WINDOWS_SERVER_EVAL_x64FRE_en-us_1.iso"

* Select `Windows Server 2019 Standard Evaluation (Desktop Experience)` for installation

![image](https://github.com/user-attachments/assets/b55b353a-316c-4d50-ad14-eb626762c42d)

* Continue selecting the default options for the installation configuration (Agree to the Terms and Conditions, and select storage devices) and then start the installer.

## Sysprepping A Base Snapshot
* On first startup, Press `Ctrl + Shift + F3` to skip Admin Password (useful for sysprepping a clean base image)
* Following this, Navigate to Windows Settings + make sure that the Current windows system is up to date before continuing to the next step
* (Info on how to configure SSH goes here - you also want to ensure that you have key access available if you need it)
* Setting up OpenSSH for windows Server 2019 --> Useful Link [Here](https://techcommunity.microsoft.com/t5/itops-talk-blog/installing-and-configuring-openssh-on-windows-server-2019/ba-p/309540)

```powershell
# Commands used to install/enable OpenSSH on Windows
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

* From here, open a new cmd terminal and run `sysconfig`.
  * Set Windows Update to `Manual` after configuring SSH + ensuring all updates have been installed.
  * Configure `Time Zone` to use `Eastern Standard Time`
* Install VMWare Tools
  * In ESXI > Select AD01 VM > Actions > GuestOS > Install VMWare Tools (mounts VMWare Tools CD/DVD ROM to system)
  * Navigate to the newly mounted VMWare Tools ROM and Run `setup64` (Use default options)
  * Restart System

From here, you should be able to verify a successful VMWare Tools Installation via the ESXi Status Page for the AD01 VM

![{F682BDAE-3861-42E8-BCD7-906E57DC660E}](https://github.com/user-attachments/assets/e973fbce-a1c3-462e-8fa3-9bd11dbf0d8c)



* Creating a Deployer Management Account and Sysprepping AD01
  * You can use the following script below to Sysprep the system

```Powershell
# Script used to configure a new "Deployer" User Account and Sysprep the system 
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

* After the sysprep is completed: Power off the VM > Change the network adapter to the `480-Internal` network > Change the CDROM to Host Device > and create a new VM snapshot called `Base`

<img width="776" height="512" alt="image" src="https://github.com/user-attachments/assets/e0c48930-293a-4011-a6db-975c212d9b28" />

<img width="473" height="348" alt="image" src="https://github.com/user-attachments/assets/ab45a684-aecc-4791-964d-c96cb5063f86" />

### Additional Troubleshooting
Post Sysprep we need to make sure that the Base VM’s MAC address is cleared for future deployments (avoiding MAC Address Conflicts). In the event that ESXi is unable to assign a new MAC address for new cloned systems, please proceed with the troubleshooting instructions below. Otherwise you should be able to skip this step for troubleshooting.

To ensure that we get new MAC addresses for our cloned Base VM Images, we can edit the affected Base VM and remove/add a network adapter. From here we can verify that the MAC Address Field is blank, which will allow a new MAC Address to be assigned to any new clone deployments of the base VM on first startup.

<img width="524" height="154" alt="image" src="https://github.com/user-attachments/assets/80c7efcb-b457-459c-97cd-cffaceb4a358" />

## AD01-480 Configuration via Mgmt01
From here, we can proceed with the configuration of our AD01 for the SEC-480 range environment. In terms of this assignment, we need to install and configure ADDS, DNS, and DHCP through SSH on Mgmt01. 

To enable configuration of AD01 from Mgmt01, we first needed to set a static IP for AD01 to allow SSH into the host (Here this was set as `10.0.17.4`)

(SSH to AD01 on Mgmt01)
