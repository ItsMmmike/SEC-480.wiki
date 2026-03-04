## Extracting Base VMs From Existing VM Snapshots

In this milestone, we create Base VMs of WinSrv19, Vyos, and Ubuntu Server 25.10 to be used in future milestone deployments. To complete this task, PowerCLI was used to automate and ensure consistency of Base VM creation.

### Base VM Extraction Process: 
1. We create a temp Linked Clone of an existing VM Snapshot
2. Create a Full Clone VM using the temp Linked Clone
3. A "Base" snapshot of the Full Clone VM is taken
4. We delete the Linked Clone VM used to create the Full Clone VM
5. The New Full Clone VM is now in a "Deployment Ready" state for future deployments

Once our Base VMs have been prepped and snapshotted, we should now be able to create generic linked clones that use DHCP and have standard users created.

### Windows Server 2019 Image Extraction

The following PowerCLI bash script was used to create my "WinSrv19-GUI.base" VM:

```powershell
# Connect to vSphere Server
$vserver = "vcenter.michael.local"
Connect-VIServer($vserver)

# Source VM Info
$vm=Get-VM -Name DC01-Steel-480
$snapshot = Get-Snapshot -VM $vm -Name "base1"
$vmhost = Get-VMHost -Name "super21.michael.local"
$ds = Get-Datastore-Name datastore2-super21
$linkedname = "{0}.linked" -f $vm.name

# Create temp VM
$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

# Create Full VM from temp
$newvm = New-VM -Name "WinSrv19-GUI.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds

# Snapshot for new VM
$newvm | New-Snapshot -Name "Base"

# Cleanup temp linked clone VM
Get-VM $linkedname | Remove-VM
```

The resulting VM creation can be seen below:

<img width="946" height="431" alt="image" src="https://github.com/user-attachments/assets/78380d8b-fc2f-4b65-9b18-873e13010966" />


### Vyos Image Extraction

The following PowerCLI bash script was used to create my "vyos.base" VM:

```powershell
# Connect to vSphere Server
$vserver = "vcenter.michael.local"
Connect-VIServer($vserver)

# Source VM Info
$vm=Get-VM -Name vyos
$snapshot = Get-Snapshot -VM $vm -Name "base"
$vmhost = Get-VMHost -Name "super21.michael.local"
$ds = Get-Datastore-Name datastore2-super21
$linkedname = "{0}.linked" -f $vm.name

# Create temp VM
$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds -Confirm:$false

# Create Full VM from temp
$newvm = New-VM -Name "vyos.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds -Confirm:$false

# Snapshot for new VM
$newvm | New-Snapshot -Name "Base"

# Cleanup temp linked clone VM
Get-VM $linkedname | Remove-VM -Confirm:$false
```

The resulting VM creation can be seen below:

<img width="858" height="312" alt="image" src="https://github.com/user-attachments/assets/f68d996b-fd07-4350-897b-9f49854f2762" />


### Ubuntu Server 25.10 Image Extraction

The following PowerCLI bash script was used to create my "ubuntu-server-25.10.base" VM:

```powershell
# Connect to vSphere Server
$vserver = "vcenter.michael.local"
Connect-VIServer($vserver)

# Source VM Info
$vm=Get-VM -Name "ubuntu-server-25.10"
$snapshot = Get-Snapshot -VM $vm -Name "base"
$vmhost = Get-VMHost -Name "super21.michael.local"
$ds = Get-Datastore-Name datastore2-super21
$linkedname = "{0}.linked" -f $vm.name

# Create temp VM
$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds -Confirm:$false

# Create Full VM from temp
$newvm = New-VM -Name "ubuntu-server-25.10.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds -Confirm:$false

# Snapshot for new VM
$newvm | New-Snapshot -Name "Base"

# Cleanup temp linked clone VM
Get-VM $linkedname | Remove-VM -Confirm:$false
```

The resulting VM creation can be seen below:

<img width="856" height="287" alt="image" src="https://github.com/user-attachments/assets/490f7278-f984-41f4-957f-a1361520a6bf" />
