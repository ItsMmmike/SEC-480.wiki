# Configuring vCenter AD SSO Integration
> In this milestone, we configure an AD SSO Integration for our vCenter Server in order to be able to setup user permissions for users/groups within the AD Domain. This is useful in enterprise environments as it can allow organizations to have more control how specific users and groups are able to interact with their internal/virtual resources.

## Pre-Reqs:
* Make sure that both AD01 and the vCenter Server are both using the same NTP Server (`pool.ntp.org`) - Important as both servers need to be able to sync with each other within a specific time-frame for this to work
* Ensure that both your AD Domain and vCenter Environments have been set up and are in proper working order (See previous Guide Pages for more info)

### Configuring vCenter via the Web Server Management Console
> Once vCenter has been installed, you can configure additional settings such as NTP and vCenter Server Access

* In order to access the Web Management Console, open a web browser and navigate to `https://vcenter-server-name-here.name.local:5480`
* Here I verify that the Time zone and NTP Settings are correct for my vCenter Server

![image](https://github.com/user-attachments/assets/f4c48afd-7bf1-409b-9f78-2c8321cfd39f)

## Configuring NTP Servers for AD01

### WinSrv NTP Config (PowerShell)

On AD01, Open up a new Administrator PowerShell Terminal and run the following commands to setup NTP:
```powershell
# Uses W32tm to check NTP time sync status
w32tm /query /status

# Sets time AnnounceFlags to "5" (Indicates reliable source)
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\services\W32Time\Config" -Name "AnnounceFlags" -Value 5

# Specify Specific NTP Pool Servers to Use (For this install, I'll use "pool.ntp.org")
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\w32time\Parameters" -Name "NtpServer" -Value pool.ntp.org

# Enables NTP Server
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\w32time\TimeProviders\NtpServer" -Name "Enabled" -Value 1

# Restart the Windows Time Service
Restart-Service w32Time

# Resyncs Windows Time Service
w32tm /resync

```

```powershell
### Troubleshooting:
- Ensure that your system can connect to the specified time server pool (ipconfig /flushdns > ping)
- Verify NTP Sync Status using "w32tm /query /status"

# Configure NTP Server Settings via w32tm (use if above doesn't work)
w32tm /config /manualpeerlist:<ntp ip address> /syncfromflags:manual /reliable:yes /update
Restart-Service w32Time
w32tm /resync

```

* A successful Windows NTP Time Sync should look similar to the screenshot below VV

![image](https://github.com/user-attachments/assets/64ffd4cf-f825-4e39-a893-624742a4df3c)

## Adding a New AD Identity Source to vCenter:
* In vCenter: Navigate to `Administration` > `Single Sign On` > `Configuration` > Select `Identity Provider` > `Active Directory Domain` > Fill out information needed to join vcenter to your AD Domain.

![image](https://github.com/user-attachments/assets/c42b556a-165e-42e3-80d1-b044214d7e69)

> [!Note]
> Make sure to reboot the vCenter Server to apply the new changes.

<img width="688" height="431" alt="image" src="https://github.com/user-attachments/assets/1fe7dfee-6db7-472d-9b2a-79951d2c1141" />

* Next we need to create the following users and groups in AD that will be used to login and access our vcenter environment.

<img width="870" height="510" alt="image" src="https://github.com/user-attachments/assets/e38ca63b-7740-4d02-a72b-d5146f641907" />

<img width="799" height="424" alt="image" src="https://github.com/user-attachments/assets/610c4687-7950-423b-88b3-7082c2357be9" />

* From here, we need to add our AD as a vcenter identity source to allow login and management from Domain Users. Navigate to `Administration` > `Single Sign On` > `Configuration` > Select "Identity Sources" > Select "Add" and specify Identity Source Type as "Active Directory over LDAP"

<img width="887" height="748" alt="image" src="https://github.com/user-attachments/assets/523b93cd-dea3-42d9-99f0-d9bbfe1d97cb" />

* Your AD Domain should now be selected as the default/primary Identity Source used to login to vCenter similar to the screenshot below.

<img width="1204" height="311" alt="image" src="https://github.com/user-attachments/assets/ef59a5b7-79c9-45c2-ad48-d8ace3cc46ff" />


## Adding Domain Admins to the vCenter Administrator Group
> This essentially allows domain admins to have admin privileges to access the vCenter environment.

* On AD01, I created a new "vSphere-Admins" Global Security Group and added Domain Admins to this Group (this includes my "mike-adm" user)

![image](https://github.com/user-attachments/assets/bf654628-487b-407a-b7a8-4d761ff0f01e)

* To add the new "vSpehre-Admins" group to the vSphere Administrator Group, I first navigated to `vCenter` > `Administration` > `Single Sign On` > `Users and Groups` > Under `Groups` I selected `Administrators` > Clicked on `Edit`, then added the michael.local "vSphere-Admins" group to the vCenter Administrators Group.

![image](https://github.com/user-attachments/assets/b97596e1-0810-407b-9758-6bdf57891cb8)

* Lastly, you should now be able to login and manage vCenter using my "mike-adm" domain admin user


![image](https://github.com/user-attachments/assets/b5771859-9649-4e5c-9d2c-13ee0833e7d3)
