## Configuring new Win Server IP via PowerCLI
> Config is needed so that we can connect and configure the rest of ADDS setup via Ansible

After deploying a new Win Server 2019 VM, I proceeded to use my new 480Util function "Set-WinIP" to set the IP of my new Blue21-DC01 VM

<img width="883" height="743" alt="image" src="https://github.com/user-attachments/assets/680ecd31-ef45-4a60-a47b-ab0141babb69" />

The new "Set-WinIP" function can be seen below, and was called using my 480-driver.ps1 script file:

```powershell
function Set-WinIP () {
    
    Write-Host "Configuring IP for Windows VM Host..." -ForegroundColor Yellow
    # Vars
    $vm = Read-Host -Prompt "Enter VM to configure" # blue21_DC-01
    $user = Read-Host -Prompt "Please enter guest user to run command" 
    $pass = Read-Host -Prompt "Please enter the password for the guest user" -AsSecureString
    $pass2 = [System.Net.NetworkCredential]::new("", $pass).Password
    $script = @"
netsh interface ip set address "Ethernet0" static 10.0.5.5 255.255.255.0 10.0.5.2
netsh interface ip set dnsservers "Ethernet0" static 10.0.5.2
ipconfig /all
"@

    # Command
    $output = Invoke-VMScript -VM "$vm" -ScriptText "$script" -GuestUser "$user" -GuestPassword "$pass2" -ScriptType PowerShell
    Write-Host $output.ScriptOutput
    Write-Host "Configuration Complete!" -ForegroundColor Green

}
```

## Configuring ADDS via Ansible
For this deployment, I used the following ansible inventory to configure my new Windows ADDS:

```yaml
---
all:
  children:
    windows:
      hosts:
        win_server:
          ansible_host: 10.0.5.5
          hostname: blue-dc01
  vars:
    ansible_user: deployer
    gateway: 10.0.5.2 
    name_server: 10.0.5.2
    ansible_shell_type: powershell
```


The following ["adds-deploy.yml"](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone9/adds-deploy.yml) ansible playbook below was used to deploy 

```yaml
# Playbook used to deploy ADDS onto a Windows Server
- name: Deploy ADDS
  hosts: win_server
  vars_prompt:
    - name: "admin_pass"
      prompt: "Please enter a new admin password"
      private: yes
      confirm: yes
    - name: "recovery"
      prompt: "Please enter recovery password for domain"
      private: yes
      confirm: yes

  tasks:
    - name: Set new admin user password
      ansible.windows.win_user:
        name: administrator
        password: "{{ admin_pass }}"
        state: present

    - name: Set hostname
      ansible.windows.win_hostname:
        name: "{{ hostname }}"
      register: hostname_change

    - name: Reboot hostname config
      ansible.windows.win_reboot:
      when: hostname_change.reboot_required

    - name: Install ADDS role
      ansible.windows.win_feature:
        name: AD-Domain-Services
        state: present
        include_management_tools: yes
      register: ad_ds

    - name: Create new AD forest
      microsoft.ad.domain:
        dns_domain_name: blue21.local
        safe_mode_password: "{{ recovery }}"
        domain_netbios_name:
      register: domain_creation

    - name: Reboot for ADDS initial config
      ansible.windows.win_reboot:
        test_command: 'exit (Get-Service -Name DNS).Status -ne "Running"'
      when: domain_creation.reboot_required

    - name: Set DNS forwarder
      ansible.windows.win_shell: |
        Add-DnsServerForwarder -IPAddress "{{ name_server }}"

    - name: Wait timer for AD config
      ansible.builtin.pause:
        seconds: 90

    - name: Copy OU script
      ansible.windows.win_copy:
        src: ~/Documents/SEC-480/Milestone9/deploy_ou.ps1
        dest: C:\Users\Administrator\deploy_ou.ps1

    - name: Run OU script
      ansible.windows.win_shell: |
        powershell -ExecutionPolicy Bypass -File C:\Users\Administrator\deploy_ou.ps1
```

During the OU configuration step for this playbook, I used the following script [deploy_ou.ps1](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone9/deploy_ou.ps1) to create the new OUs in my new Blue21 AD Domain:

```powershell
# Script used to deploy OU groups for milestone 9
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "Blue21" -Path "DC=blue21,DC=local"

New-ADOrganizationalUnit -Name "Accounts" -Path "DC=blue21,DC=local"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=Accounts,OU=Blue21,DC=blue21,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=blue21,DC=local"
New-ADOrganizationalUnit -Name "Servers" -Path "OU=Computers,OU=Blue21,DC=blue21,DC=local"
New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Computers,OU=Blue21,DC=blue21,DC=local"
```

The result of the OU configuration can be seen below:

<img width="379" height="223" alt="image" src="https://github.com/user-attachments/assets/4f247b36-5ea9-40c1-9ce8-ee00a984d889" />

The following command was used to run the ansible playbook:

```shell
ansible-playbook -i inventory.yml adds-deploy.yml --ask-pass
```

>[!Note]
> The playbook should be run in same directory as Milestone 9 content as it will attempt to pull the OU configuration script from the same directory.

## Validating Setup:

To validate my AD setup, I inititiated an SSH login via my Mgmt01 and ran the following commands to confirm that the ansible settings were properly applied:

```powershell
hostname
whoami
Get-ADGroupMember -Identity "Domain Admins"
Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE,DC=local' | Format-Table Name
```