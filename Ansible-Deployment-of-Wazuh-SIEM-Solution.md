## Pre-Setup
Before we can start provisioning our new SIEM solution, we first need to setup the environment used to run these services. For this milestone deployment, I decided to clone x2 Rocky10 VMs which will run the Wazuh Services and Agent respectively. 

### VM Deployments
These VMs were deployed using my 480 Util Driver provisioning script [here](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone5/modules/480-utils/480-driver.ps1).

Each VM used the following specs:
* 2 CPU
* 4GB RAM
* 30GB HDD
* BlueX Network

### Ansible Inventory File
For this milestone, I configured my ansible inventory file as shown below:

```yaml
---
all:
  children:
    wazuh:
      hosts:
        wazuh_server:
          ansible_host: <Current-Assigned-IP-Here>
          hostname: wazuh-server
          lan_ip: 10.0.5.10
        agent:
          ansible_host: <DHCP-IP-Address-Here>
          hostname: wazuh-client
      vars:
        device: ens33
  vars:
    ansible_user: deployer
    gateway: 10.0.5.2 
    name_server: 10.0.5.2
```

### Wazuh Server Provisioning
Before configuring Wazuh, I decided to set a static IP and hostname for my Rocky host using the following ansible playbook - [wazuh-prereq.yml](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone8/wazuh-prereq.yml):

```yaml
# Playbook used to provision rocky hosts
- name: wazuh server pre-setup
  hosts: wazuh_server

  tasks:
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

To run, I used the following command:
```shell
ansible-playbook -i inventory.yml wazuh-prereq.yml --ask-pass -K
```

## Configuring Wazuh Server
The following ansible playbook is used to


To run, I used the following command:
```shell
ansible-playbook -i inventory.yml wazuh-deploy.yml --ask-pass -K
```

## Configuring Wazuh Agent
Here, I used this ansible playbook to deploy my Wazuh Agent onto the second rocky host. This will setup and enable the new Wazuh agent service so that it registers with our Wazuh Server on the first rocky host.

The playbook used as as follows [Here](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone8/agent-deploy.yml):

```yaml
# Playbook used to provision rocky hosts
- name: wazuh server docker deploy
  hosts: agent

  tasks:
    - name: Configure wazuh agent
      ansible.builtin.shell: |
        cd ~/
        sudo curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='10.0.5.10' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm
      become: true

    - name: Configure wazuh agent service
      ansible.builtin.systemd_service:
        name: wazuh-agent.service
        enabled: true
        state: restarted
        daemon_reload: true
      become: true
```

To run, I used the following command:
```shell
ansible-playbook -i inventory.yml agent-deploy.yml --ask-pass -K
```

## Testing Alerting
In order to test and verify that our Wazuh Alerts work for our endpoint agents, I used the [Ansible Playbook](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone8/sus.yml) below to unsuccessfully attempt to login to the root user account to run an arbitrary command. 

```yaml
# Playbook used to provision rocky hosts
- name: sus activities for wazuh agent
  hosts: agent

  tasks:
    - name: Cool activity # Fail attempt to run command as different user
      ansible.builtin.shell: |
        echo "very cool text here"
      become: true
      become_user: "root"
      ignore_errors: true
      vars:
        ansible_become_pass: "very_secure_password_here"
      delegate_to: agent
   
```

This action is expected to fail as the provided sudo password is incorrect, which should generate an alert on our Wazuh Dashboard.

To run, I used the following command:
```shell
ansible-playbook -i inventory.yml sus.yml --ask-pass -K
```