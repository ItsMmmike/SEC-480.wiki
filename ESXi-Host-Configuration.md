## Configuring Datastores
In order to configure Datastores on the ESXi Web Interface: 
1. Navigate over to `Storage` > Select `Datastores` > Click on `New Datastore`
2. Select `Create new VMFS datastore`
3. Specify the storage device to use for the new datastore + specify a new datastore name (In my case, I used: `datastore1-super21`)
4. Select Default options for `Partitioning Options`
5. Select `Finish` to create the new datastore

### Configuring Datastore "ISOs" Directory + Adding New ISOs
* Following the creation of the new datastore, you should now be able to access its file directory by Navigating to the Main Menu > Selecting `Storage` > Right-Click your new datastore > And lastly, selecting "Browse" in the sub-menu.
* From here, you should be able to select the datastore and hit `Create Directory` to add a new folder to your datastore (In my case, I created a new directory named "ISOs" to store all of my VM ISOs needed for class)
* Lastly, you can upload files such as ISOs to the datastore by selecting the `Upload` button and specifying the file you wish to upload

<img width="811" height="192" alt="{F9932DAD-82D4-4296-A4C5-02AE5B3CD4EA}" src="https://github.com/user-attachments/assets/c316e134-e624-4053-a9ca-6efc8c42cde1" />

> Screenshot of me successfully uploading ISO files onto my ESXi datastore for the VyOS and Xubuntu installers

## Configuring Virtual Networking
* In order to create a new Virtual Host-Only network on the ESXi Server, First Navigate to `Networking` > `Virtual Switches` > `Add Virtual Switch` > `Configure new Virtual Switch Settings` > Specify a new name for your new vSwitch and click `Add` (This should look similar to below)

<img width="506" height="323" alt="{17883865-7913-474C-97E2-B4B4A322B9B0}" src="https://github.com/user-attachments/assets/11037fde-cd3c-44c8-b855-91bd935f420b" />

<img width="737" height="221" alt="{95BC43F5-93B1-4E2C-8CA7-176EFF13529B}" src="https://github.com/user-attachments/assets/852a35f8-20f3-41e6-8db3-efd101d4dfb2" />

* Lastly, we need to configure a new Port Group for the new vSwitch in order to allow VMs to connect to the new Network.
* This can be done be Navigating to `Networking` > `Port groups` > `Add port group` > `Configure new port group settings` > Specifying a new name for the new Port Group ("480-Internal") and clicking on `Add`. (This should also look similar to below)

<img width="503" height="314" alt="{5E94A5AE-86B5-4429-8476-F8BDEA09F9C9}" src="https://github.com/user-attachments/assets/3fa21726-7c80-4d3e-9cff-2e64b460f0ea" />

<img width="1231" height="310" alt="{D9B824CA-AD44-47F0-9BE5-F01AC37D1362}" src="https://github.com/user-attachments/assets/c400ce68-7150-4cd6-9790-07de4a3514c9" />

> From here, you should now be able to use the newly created network to connect to local VMs
