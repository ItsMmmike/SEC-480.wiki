# BlueX FW Config - Part 1
> [!Note]
> This segment of setup will mostly cover basic ansible setup and run a ping test on the blueX fw host

## Installing Ansible on Mgmt01
> In order to post-provision our new deployed VMs for the BlueX Range Environment, we will be using Ansible automation for this setup.
On Mgmt01, we will need to first install ansible dependencies

```
# Ansible Dependencies
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

```
# Disable Host Key Checking for Ansible Hosts
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

Once this is completed, we now need to configure an inventory file which will store information about the hosts we will manage. This will be necessary if we want to run Ansible playbooks on our hosts later on.

For this setup, I will be using the following `inventory.yml` file which contains information about my `blue21-fw` host:

```
---
blue:
  hosts:
    blue21-fw:
      ansible_host: 10.0.17.103
      ansbile_user: vyos
```

Once we have our `inventory.yml` file, we can now run the following command to verify that the inventory file is formatted correctly and will work with our ansible deployments:

```
ansible-inventory -i <path-to-inventory-file> --list
```

Successful output should look similar to below:

<img width="730" height="523" alt="image" src="https://github.com/user-attachments/assets/94377228-6dc0-413c-8879-74af3617458c" />



## Verifying Ansible Functionality
Now that we have Ansible and our inventory file configured on Mgmt01, we can run an Ansible Ping against our Vyos Inventory Host to verify that connectivity is working as intended.

To do this, first navigate to the same directory as the `inventory.yml` file and run the following command:

```
ansible -i inventory.yml all -m ping --ask-pass
```

Screenshot of a successful Ansible Ping of my `blue21-fw` host:

<img width="799" height="319" alt="image" src="https://github.com/user-attachments/assets/bb5119ed-eeed-446c-a4c2-217e638cf6f9" />

# BlueX FW Config - Part 2
> [!Note]
> This segment will cover the ansible inventory, playbook, and jinja template used to post-provision and configure the vyos blueX fw host that was deployed above.

## Overview
In order to configure our vyos blueX fw, I've created an ansible playbook as well as a jinja template that will be used to set network settings as well as update the user password. Additionally, the inventory file has been updated to provide additional variables to be used in jinja template as its configuration gets copied over to the blueX fw host.

This works as follows, the ansible playbook uses the inventory file to source information used to connect to the blueX fw host as well as pull additional variables to be used in the jinja template. The ansible playbook will run tasks to set the user password hash, copy over the jinja template config to the vyos host, then sleep script and reboot the system.

## Ansible inventory file update
In order to be able to pass specific host variable, I've updated my existing inventory.yml file with variables that will be used by the vyos jinja template in the ansible playbook deployment (as shown below)

```yaml
---
blue:
  hosts:
    blue21-fw:
      ansible_host: 10.0.17.200
      ansible_user: vyos
      hostname: blue21-fw
      mac_address: 00:50:56:bf:0a:3f
      wan_ip: 10.0.17.200/24
      lan_ip: 10.0.5.2/24
      lan_net: 10.0.5.0/24
      def_ftw: 10.0.17.2
      nameserver: 10.0.17.4
      dns_listen: 10.0.5.2
```

## Vyos Jinja Template
This jinja template contains the config.boot configuration file needed for. Once the ansible script runs, the template variables will be replaced with variables from the inventory file as well as the user password hash. From here, the jinja template config file with filled variable value will be copied over to the blueX fw target host.

Jinja Template for `blueX-fw` can be found --> [Here](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone6/vyos/config.boot.j2)

## Vyos-Deployment Ansible Playbook
The following ansible playbook was created and used to post-provision my vyos blueX fw host. Once running, it will prompt the user to enter a new vyos users password which will then be converted to a sha512 hash. The hashed password and inventory.yml variables will then be used with the jinja template to configure the config.boot file for the vyos firewall. Lastly the vyos host will enter sleep then reboot to apply changes.

```yaml
- name: vyos deployment post-provisioning
  hosts: blue21-fw
  vars_prompt:
    - name: password
      prompt: enter new vyos pass here
      private: true
  tasks:
    - name: set vyos password
      ansible.builtin.set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    - name: load config from template
      become: yes
      ansible.builtin.template:
        src: ./vyos/config.boot.j2
        dest: /config/config.boot
        mode: "0755"
        owner: root
        group: vyattacfg
    - name: reboot and apply config
      become: true
      ansible.builtin.shell: nohup bash -c "/usr/bin/sleep 3 && /usr/sbin/shutdown -r  now" &
```

To use, clone the [git repo](https://github.com/ItsMmmike/SEC-480) then navigate to `Milestone6`. Then run the following command:

``` bash
ansible-playbook -i inventory.yml vyos-deployment.yml --ask-pass
```

