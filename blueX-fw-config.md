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
