## Installing vCenter onto an ESXi Server
> In this milestone, we configure a new vCenter Server in order to more easily manage our virtual environment through a web console interface as well as provide the API for developing and managing the virtual environment.

### Pre-Reqs:
* To install vCenter, we first need a vCenter/VCSA iso installer file as well as valid licenses to install onto our vCenter server once it is fully installed.
  * Once you obtain a VMWare VCSA installer, you can upload it to your ESXi Server's datastore in order to be mounted onto Mgmt01.
  * In this scenario, Mgmt01 will be used to run the installer script which will connect with the local ESXi server to create the new vCenter Server VM
> [!Important] 
> Make sure to change the DNS on Mgmt01 to point towards our AD01 Server, this is needed for the script to be able to locate our ESXi Server as well as to help setup vCenter to work with our local AD Domain at a later point.

### Installing VMWare VCSA/vCenter via the Installer Script (Pt.1 Deploy vCenter Server)
* On Mgmt01, mount the ISO Installer File onto the VM's CD/DVD ROM drive
* Next, verify that the ISO file has successfully mounted to your Linux system 
  * This can be done by running the following command: `cd /media/<user>/VMware\ VCSA/vcsa-ui-installer/lin64`
  * If the ISO file did not mount, you can use this command instead to mount the ISO file to your system: `"sudo mount /dev/cdrom /mnt"`

<img width="665" height="167" alt="{3AE645AA-47C9-4029-9637-61793D68B18D}" src="https://github.com/user-attachments/assets/d2edd3ae-f2a2-4d2c-92ec-0f41ccc0cb75" />

> Screenshot of the VCSA ISO Installer file successfully mounted to the Mgmt01 system

* Following this, we can start the installation by running `./installer` (The Screen should look similar to below)

<img width="676" height="480" alt="{73E17B2D-2255-466C-9668-66BCA0354BF2}" src="https://github.com/user-attachments/assets/bea15594-4ae3-40ed-ba6e-843b84ebe58f" />

> Screenshot of the VCSA 8.0 Installer Script menu

<img width="895" height="200" alt="{C6C9576D-E67C-4844-97C7-90E5429E2DC2}" src="https://github.com/user-attachments/assets/109e1d3b-5d08-460e-a790-bc08f2779fff" />

> [!Note]
> In the event that you get an error similar to above, try running the following command instead `./installer --no-sandbox`. This issue appears to affect install executables run on Ubuntu 24.04+ due to sandboxing not working correctly.
> Additional Information can be found in this article --> [Here](https://community.broadcom.com/vmware-cloud-foundation/discussion/vcenter-vcsa-ui-installer-wont-launch-for-some-linux-desktop-users)

* From here, I click on "Install" and Configured the following settings:
  * Specified VM Name for the new VCSA Server ("vcenter")

![image](https://github.com/user-attachments/assets/e82bc03f-8bd6-4543-bcd1-318258685bc6)

  * Specified a Deployment Size of "Small" with a Storage Size of "Default"

![image](https://github.com/user-attachments/assets/29773f4e-3032-4a14-bae5-5e6161778a8b)

  * Selected "Datastore1" as my Datastore with "Thin Disk Mode" Enabled

<img width="586" height="449" alt="{9B05F15F-FEDC-4230-B7DB-56331D002BF3}" src="https://github.com/user-attachments/assets/61d35f47-dba2-4bd5-ad2a-a27e13650fd3" />

  * Lastly I configured the necessary network settings for my new vCenter VM and clicked on "Finish" to complete the first step process

<img width="496" height="417" alt="{B3250064-2E75-4D67-8EA4-CDA04CE40C0B}" src="https://github.com/user-attachments/assets/db694ccd-45cb-4bf0-bb4c-f2e112b31820" />

***

From here, we will need to wait ~10-30 minutes for the vCenter server VM to be deployed and installed.

![image](https://github.com/user-attachments/assets/d29c0ecd-4088-4912-8442-e992b6bea835)

* When Stage 1 completes, you should see a screen similar to the snapshot below. Once here, we are ready to move onto Stage 2 of the vCenter Server Installation.

![image](https://github.com/user-attachments/assets/dada86f3-88a2-4d3c-a026-180a313100c1)

> Screenshot of vCenter Server Installation Stage 1 successfully completed

### Installing VMWare VCSA/vCenter (Pt.2 Set Up vCenter Server)
> For this next step, we will be configuring some additional settings needed to finalize the installation of the vCenter Server

* During this step, the following setting will be configured:
  * vCenter Server Configuration --> Here we need to set the vCenter Server to use the "pool.ntp.org" NTP Server in order to ensure that its system time can properly sync up to AD01 (**Important for when we configure AD SSO Logins + Join vCenter to AD)

![image](https://github.com/user-attachments/assets/34aeee69-3e5a-45e7-876a-3f9d52460eb0)

* Next, create a new SSO Domain similar to the screenshot below 

> [!Note]
> This is the default SSO domain and admin users which can be used to log into vCenter and its admin management console

* When prompted to create a "vsphere.local" admin user --> Make sure to keep these creds in a safe place as you can lock yourself out of your own vCenter environment without this.

![image](https://github.com/user-attachments/assets/102e5454-c702-4690-b952-415b734b7a5b)

* Note: When configuring this vCenter Environment --> We did not join CEIP (keep the box unchecked here)

* Following this, click "Finish" to finalize the Stage 2 Installation

* When Stage 2 completes, you should see a screen similar to the snapshot below. From here, we can now log into the vCenter Management Web 

![image](https://github.com/user-attachments/assets/e3104d4c-40fa-4705-a2ed-9afd37a36e0a)

## vCenter Web GUI Configuration
> Here, we will add our existing ESXi Server and Datastore onto the new local vCenter environment

* In a web browser, navigate to vCenter (`https://vcenter-server-name-here.name.local`) and Login using the vsphere.local SSO Admin User
* Once your are logged into your environment, we can navigate over to the vCenter Inventory Tab, Right-Click and create "New Datacenter" (In this environment, I created a new "480-Michael" datacenter)

![image](https://github.com/user-attachments/assets/32f23716-ace6-4329-af75-b1469d1dc4cf)

![image](https://github.com/user-attachments/assets/b020c6e5-5fb1-4c26-9f8d-361cca41c2b8)

* From here, I can add my "Super21" ESXi Host Server to the "480-Michael" Datacenter so that we can manage its VMs and virtual environment using vCenter.
> [!Note] 
> Make sure to disable "Lockdown mode" when joining a new ESXi host to the Datacenter as this can prevent regular access to the ESXi Host Server (configure accordingly depending on the needs of the environment you are supporting).

![image](https://github.com/user-attachments/assets/7e1dcd1f-9b2d-4e52-a9e3-0440855a7d3c)

![image](https://github.com/user-attachments/assets/9e7e4a82-a02e-493c-b46b-ec4f6c31b855)

> Screenshot of the initial config I used to add the ESXi Server to my new vCenter Datacenter

![image](https://github.com/user-attachments/assets/dc11b22b-1ad6-4442-b924-b8e5f2dd854c)
> Screenshot of my Super13 ESXi Server VMs now present on the vCenter Server