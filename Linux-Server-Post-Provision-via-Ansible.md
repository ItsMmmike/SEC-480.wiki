## Overview
Following the initial setup of DHCP and networking on our FW-BlueX gateway, we can now proceed with the Ansible post provisioning of our new Linux hosts. These Linux hosts will include both Rocky 10 and Ubuntu Server 25.10 VM that we cloned onto the BlueX LAN network using my PowerCLI VM deployment Script/Functions. 

Ansible is useful here as it can allow us to apply additional configurations to our VMs post deployment (configurations are not applied beforehand as Base VMs are intended to be generalized templates that can be used for many different applications). These configurations will involve setting passwordless SSH (via SSH keypairs), adding an entry for configuring a static IP, and updating system hostname. 

### Inventory File Used: [inventory2.yml](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone7/inventory2.yml)
```yaml
---
all:
  children:
    rocky:
      hosts:
        rocky-01:
          ansible_host: 10.0.5.75
          hostname: rocky-01
          lan_ip: 10.0.5.10
        rocky-02:
          ansible_host: 10.0.5.76
          hostname: rocky-02
          lan_ip: 10.0.5.11
        rocky-03:
          ansible_host: 10.0.5.77
          hostname: rocky-03
          lan_ip: 10.0.5.12
      vars:
        device: ens33
    ubuntu:
      hosts:
        ubuntu-01:
          ansible_host: 10.0.5.83
          hostname: ubuntu-01
          lan_ip: 10.0.5.30
        ubuntu-02:
          ansible_host: 10.0.5.84
          hostname: ubuntu-02
          lan_ip: 10.0.5.31
      vars:
        device: ens34
  vars:
    ansible_user: deployer
    public_key: "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJXBhxNPG5dmXnJDJJn/ifpjQkhRz4+owE0K8wyb5ZuQ mike-adm@mgmt01-copper"
    gateway: 10.0.5.2 
    name_server: 10.0.5.2
```

## Pre-Setup
I used the following script here to bulk deploy my Rocky and Ubuntu VMs. This script requires PowerCLI and my 480Utils module. 

```powershell
# Driver File for running 480 Module Commands

# Load 480-Util Module
Import-Module './480-utils.psm1' -Force

$config = getConfig -configfile "/home/mike-adm/Documents/SEC-480/Milestone5/modules/480-utils/480.json"

# Display Banner
480Banner

# Connect VCenter Session
connectVCenter -server $config.vcenter_server

## Milestone 7 Deployments

# Vars
$vm = Get-VM -Name "$selected_vm"
$snapshot = Get-Snapshot -VM $vm -Name $config.snapshot
$vmhost = Get-VMHost -Name $config.esxi_host
$ds = Get-Datastore -Name $config.datastore
$vmnetwork = "blue21-LAN"


# Select VM
$selected_vm = selectVM($config.basevm_folder)

# Create linked clone VMs
$newname = Read-Host "Please enter a new base name for deployment VMs"
$deploy_number = Read-Host "Please enter the number of VMs you wish to deploy"
foreach ($i in 1..$deploy_number) {
    $newvm = New-VM -LinkedClone -Name "$newname-0$i" -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds -Confirm:$false
    $newvm | New-Snapshot -Name "Base"

    # Set network onto blue21-LAN
    $adapter = (Get-VM -Name "$newname-0$i" | Get-NetworkAdapter)[0]
    Set-NetworkAdapter -NetworkAdapter $adapter -NetworkName "$vmnetwork" -Confirm:$false

    # Start VMs
    Start-VM -VM "$newname-0$i" -RunAsync -Confirm:$false
    
    # Delay next deployment to avoid dhcp issues on ubuntu
    Start-Sleep -s 15
}

# Wait for system power on
Start-Sleep -s 120

# Get IP and MAC of specified VM
foreach ($i in 1..$deploy_number) {
    Get-IP("$newname-0$i")
}
```

## Provisioning Rocky Hosts
To post provision my Rocky Hosts, I used the following playbook: [rocky-config.yml](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone7/rocky-config.yml)

```yaml
# Playbook used to provision rocky hosts
- name: post provision rocky hosts
  hosts: rocky

  tasks:
  - name: create .ssh directory
    file:
      path: "/home/{{ ansible_user }}/.ssh"
      state: directory
      mode: 0700
  - name: create auth_key file
    file:
      path: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      state: touch
      mode: 0644
  - name: add deployer public key
    blockinfile:
      dest: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      block: "{{ public_key }}"

  - name: create sudoers drop-in file
    file:
      path: /etc/sudoers.d/480
      state: touch
      mode: 0440
    become: yes

  - name: create sudo drop-in file entry
    blockinfile:
      dest: /etc/sudoers.d/480
      block: "{{ ansible_user }}  ALL=(ALL) NOPASSWD: ALL"
    become: yes

  - name: change hostname
    hostname:
      name: "{{ hostname }}"
    become: yes

  - name: update hosts file
    lineinfile:
      path: /etc/hosts
      line: '127.0.1.1 {{ hostname }}'
    become: yes

  - name: set static ip
    nmcli:
      conn_name: "{{ device }}"
      ip4: "{{ lan_ip }}/24"
      gw4: "{{ gateway }}"
      state: present
      type: ethernet
      dns4:
        - "{{ name_server }}"
        - "{{ gateway }}"
      method4: manual
    become: yes

  - name: bounce box and restart
    shell: "sleep 5 && shutdown -r now"
    become: yes
    async: 1
    poll: 0
```

Command used to run Ansible playbook for Rocky Hosts 1-3:

```bash
ansible-playbook -i inventory2.yml rocky-config.yml --ask-pass -K
```


## Provisioning Ubuntu Hosts
To post provision my Ubuntu Hosts, I used the following playbook: [ubuntu-config.yml](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone7/ubuntu-config.yml)

```yaml
# Playbook used to provision ubuntu hosts
- name: post provision ubuntu hosts
  hosts: ubuntu

  tasks:
  - name: create .ssh directory
    file:
      path: "/home/{{ ansible_user }}/.ssh"
      state: directory
      mode: 0700
  - name: create auth_key file
    file:
      path: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      state: touch
      mode: 0644
  - name: add deployer public key
    blockinfile:
      dest: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      block: "{{ public_key }}"

  - name: create sudoers drop-in file
    file:
      path: /etc/sudoers.d/480
      state: touch
      mode: 0440
    become: yes

  - name: create sudo drop-in file entry
    blockinfile:
      dest: /etc/sudoers.d/480
      block: "{{ ansible_user }}  ALL=(ALL) NOPASSWD: ALL"
    become: yes

  - name: change hostname
    hostname:
      name: "{{ hostname }}"
    become: yes

  - name: update hosts file
    lineinfile:
      path: /etc/hosts
      line: '127.0.1.1 {{ hostname }}'
    become: yes

  - name: create new netplan config
    copy:
      dest: "/etc/netplan/01-netcfg.yaml"
      content: |
        network:
          version: 2
          ethernets:
            {{ device }}:
              dhcp4: no
              addresses:
                - {{ lan_ip }}/24
              routes:
                - to: default
                  via: {{ gateway }}
              nameservers:
                addresses:
                  - {{ name_server }}
                  - {{ gateway }}
      mode: 0600
    become: yes

  - name: remove old netplan config
    file:
      path: "/etc/netplan/00-installer-config.yaml"
      state: absent
    become: yes

  - name: bounce box and restart
    shell: "sleep 5 && shutdown -r now"
    become: yes
    async: 1
    poll: 0
```

Command used to run Ansible playbook for Ubuntu Hosts 1-2:

```bash
ansible-playbook -i inventory2.yml ubuntu-config.yml --ask-pass -K
```


### Fix for Ansible unable to escalate to sudo on Ubuntu 25.10 hosts
> TLDR: New versions of Ubuntu (i.e. Ubuntu Server 25.10) default to a Rust version of sudo (sudo-rs) which does not work well with ansible "become" by default. The fix for this involves reverting the host to use the old version of sudo by default as mentioned in [forum post here](https://www.reddit.com/r/selfhosted/comments/1ofrfha/using_ansible_to_patch_ubuntu_2510/).

During testing of my ansible playbooks for this milestone, I found that there were issues escalating getting ansible to escalate privileges to sudo on my Ubuntu hosts. The troubleshooting section below outlies the fix for this. 

1. Take Base Ubuntu VM and run `sudo update-alternatives --set sudo /usr/bin/sudo.ws`
2. Shutdown and Save Base Ubuntu VM and redeploy clones with fix
3. Run Ansible playbook above, and verify that the privilege escalation works


