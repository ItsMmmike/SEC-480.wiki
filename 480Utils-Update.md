# Overview
For this Week's Milestone 6 Deliverables, we configure new 480Utils PowerShell functions for managing and deploying VMs. Specifically, we add additional functions that create and configure VM Networks as well as other additional utility functionsto VMs within our range environment.

New Module Functions Include:
* `New-Network`
* `Get-IP`
* `Set-VMPower`
* `Set-Network`

> Link to my 480Utils PowerShell Module can be found here: https://github.com/ItsMmmike/SEC-480/blob/main/Milestone5/modules/480-utils/480-utils.psm1

## New-Network Function
> Function used to create a new Virtual Switch and Port Group

Function shown below takes in a config file to determine the ESXi host to deploy the new virtual switch and port group. The "netname" variable is used as the new name for the new virtual network. There are additional checks implemented to prevent virtual switch or port group deployment in the event that they already exist on the host.

``` powershell
function New-Network([PSCustomObject]$config, [String]$netname){
    # Import var
    $vmhost = $config.esxi_host
    
    # Create port group
    try {
        New-VirtualSwitch -VMHost "$vmhost" -Name "$netname-vswitch" -ErrorAction Stop | Out-Null
        # ^^We need to run a check to see if vswitch exists

        # Grab info from new created vswitch
        $vswitch = Get-VirtualSwitch -VMHost $vmhost -Name "$netname-vswitch"
        
        # User confirm task complete
        Write-Host "'$netname-vswitch' deployed successfully!" -ForegroundColor Yellow
    } catch {
        Write-Host "'$netname-vwitch' already exists... continuing task" -ForegroundColor Yellow
    }

    # Create new portgroup on new vswitch
    try {
        New-VirtualPortGroup -VirtualSwitch $vswitch -Name "$netname-LAN" -ErrorAction Stop | Out-Null
        # ^^We need to run a check to see if vswitch exists

        # User confirm task complete
        Write-Host "'$netname-LAN' deployed successfully!" -ForegroundColor Yellow
        Write-Host "Nothing left to do, Task complete!" -ForegroundColor Green

    } catch {
        Write-Host "'$netname-LAN' already exists..." -ForegroundColor Yellow
        Write-Host "Nothing left to do, Task complete!" -ForegroundColor Green
    }
}
```


## Get-IP Function
> Simple function used to display the current IP and MAC Address of the specified VM

Function here is fairly straight forward as it uses the provided VM name and attempts to get both the IP and MAC Address info from the VM's 1st Network Adapter interface. This functionality will be utilized to help with VM post-provisioning for Range Deployments.

``` powershell
function Get-IP([String]$vm) {
    # Grab IP + MAC adapter 1 info from VM
    $mac = (Get-VM -Name "$vm" | Get-NetworkAdapter)[0].MacAddress
    $getvmnet = Get-VM -Name "$vm"

    Write-Host "Grabbing IP and MAC Info for VM - '$vm'" -ForegroundColor Yellow
    Write-Host "======================================" 
    
    # IP Address for net adapter 1
    Write-Host "IP:" $getvmnet.Guest.IPAddress[0]

    # MAC Address for net adapter 1
    Write-Host "MAC:" $mac
    Write-Host ""
}
```

## Set-VMPower Function
> Utility function used to power on/off a VM within the vCenter environment

Function here is formatted with menu prompts to allow a user to select an available VM to manage, then the user is able to choose whether to power on/off the selected VM. Checks were also implemented here incase of invalid input, as well as stopping the command for cases where the VM is already the desired power state.

``` powershell
function Set-VMPower() {
    
    # Select VM from list
    Write-Host "================================================="
    Write-Host "Please select a VM from the list to power manage:"
    $index = 1
    $vms = Get-VM 

    foreach($i in $vms) {
        Write-Host "[$($index)] $($i.Name)"
        $index += 1
    }

    $selection = Read-Host "Enter Index Number Here"

    if ($selection -in 1..$vms.count) {
        $selectedVM = $vms[$selection -1].Name
        Write-Host "VM '$selectedVM' was selected" -ForegroundColor Yellow
    } else {
        Write-Host "Index out of range, please try again" -ForegroundColor Yellow
        return
    }
    
    # Set Power options for selected VMs + Prompt user if they would like to turn VM [On] or [Off]
    $vmstate = (Get-VM -Name "$selectedVM").PowerState
    Write-Host "Current power state of VM '$selectedVM': $vmstate"
    $setStatus = Read-Host "Would you like to turn the VM On or Off (on/off)"

    if ($setStatus -ilike "on") {
        # Check if VM is already on --> update user if this is the case
        if ($vmstate -eq "PoweredOn") {
            Write-Host "VM '$selectedVM' is already Powered On" -ForegroundColor Yellow
        } else {
            Write-Host "Attempting to Power On VM..." -ForegroundColor Yellow
            Start-VM -VM "$selectedVM" -RunAsync -Confirm:$true
            Write-Host "Task Complete!" -ForegroundColor Green
        }
    } elseif ($setStatus -ilike "off") {
        # Check if VM is already off --> update user if this is the case
        if ($vmstate -eq "PoweredOff") {
            Write-Host "VM '$selectedVM' is already Powered Off" -ForegroundColor Yellow
        } else {
            Write-Host "Attempting to Power Off VM..." -ForegroundColor Yellow
            Stop-VM -VM "$selectedVM" -RunAsync -Confirm:$true
            Write-Host "Task Complete!" -ForegroundColor Green
        }
    } else {
        Write-Host "Invalid option, please try again" -ForegroundColor Yellow
    }
}
```

## Set-Network Function
> Function used to configure the network adapter on a selected VM

This function consists of 3 menus that allows a user to select a VM and VM network adapter in order to assign a specified VM network by index. Each menu step has a check for input validation and configures the desired network settings once all options have been selected by the user.

``` powershell
function Set-Network () {
    # Select VM from list
    Write-Host "================================================="
    Write-Host "Please select a VM from the list to configure networking:"
    $index = 1
    $vms = Get-VM 

    foreach($i in $vms) {
        Write-Host "[$($index)] $($i.Name)"
        $index += 1
    }

    $selection = Read-Host "Enter Index Number Here"

    if ($selection -in 1..$vms.count) {
        $selectedVM = $vms[$selection -1].Name
        Write-Host "VM '$selectedVM' was selected" -ForegroundColor Yellow
    } else {
        Write-Host "Index out of range, please try again" -ForegroundColor Yellow
        return
    }

    # Get Index of network adapters for specified VM
    Write-Host ""
    Write-Host "================================================================"
    Write-Host "Please select a network adapter on VM '$selectedVM' to configure"
    $index2 = 1
    $netAdapt = Get-VM -Name "$selectedVM" | Get-NetworkAdapter

    foreach($iface in $netAdapt) {
        Write-Host "[$($index2)] $($iface.Name)"
        $index2 += 1
    }

    $selection2 = Read-Host "Enter Index Number Here"

    if ($selection2 -in 1..$netadapt.count) {
        $configAdapt = $netAdapt[$selection2 -1]
        Write-Host "Interface '$($configAdapt.Name)' was selected" -ForegroundColor Yellow
    } else {
        Write-Host "Index out of range, please try again" -ForegroundColor Yellow
        return
    }

    # User selects network from list for VM Net Adapter
    Write-Host "Please select a network to assign to adapter"

    $index3 = 1
    $networks = Get-VirtualNetwork

    foreach ($net in $networks) {
        Write-Host "[$($index3)] $($net.Name)"
        $index3 += 1
    }

    $selection3 = Read-Host "Enter Index Number Here"

    if ($selection3 -in 1..$networks.count) {
        $netSelection = $networks[$selection3 -1].Name
        Write-Host "Network '$netSelection' was selected" -ForegroundColor Yellow
        Write-Host "Configuring Network Adapter..."
        # Set Network Adapter Settings using Selected Config
        Set-NetworkAdapter -NetworkAdapter $configAdapt -NetworkName "$netSelection" -Confirm:$true
    } else {
        Write-Host "Index out of range, please try again" -ForegroundColor Yellow
        return
    }
}
```

