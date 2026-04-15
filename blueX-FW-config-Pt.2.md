## BlueX FW Configuration Overview
In order to manage our BlueX network from our Xubuntu management box, we first need to configure a static route on the FW01-480 to direct traffic destined for the 10.0.5.0/24 network. Additionally we will setup a DHCP server on the BlueX FW so that the new Linux Servers on the blueX LAN would be able to get an IP address for the Ansible configuration later on in this milestone.

## Configuring Static Route for BlueX Network
To configure the BlueX network static route, I ran the following commands on FW01-480:

```
# Add static route
config
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200

# Apply and save configuration
commit
save
```

The completed configuration should look similar to below:

<img width="658" height="416" alt="image" src="https://github.com/user-attachments/assets/945b1908-53f3-46ee-abbe-0e8b40062736" />

From here, we should now be able to ping hosts on the internal BlueX network (ex. successful mgmt01 ping to BlueX GW LAN IP)

<img width="927" height="252" alt="image" src="https://github.com/user-attachments/assets/a71050ce-6068-4b09-9e91-7874579beb06" />


## Configuring Vyos DHCP Server via Ansible
As per the requirements for this milestone, the DHCP Server service was configured on my Vyos BlueX FW host using Ansible. I used the following updated Inventory File for my BlueX FW host as well as a new playbook to setup this new service:

[inventory.yml](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone7/inventory.yml):
```yaml
---
blue:
  hosts:
    blue21-fw:
      ansible_host: 10.0.17.200
      ansible_user: vyos
      hostname: blue21-fw
      mac_address: 00:50:56:bf:11:7c
      mac_address2: 00:50:56:bf:30:3f
      wan_ip: 10.0.17.200/24
      lan_ip: 10.0.5.2/24
      lan_net: 10.0.5.0/24
      def_gtw: 10.0.17.2
      blue_gtw: 10.0.5.2
      nameserver: 10.0.17.4
      dns_listen: 10.0.5.2
      domain_name: blue21.local
      dhcp_net: BLUE21
```


[vyos-dhcp-deploy.yml](https://github.com/ItsMmmike/SEC-480/blob/main/Milestone7/vyos-dhcp-deploy.yml):
```yaml
- name: configure vyos dhcp server
  hosts: blue21-fw
  connection: network_cli
  vars:
    ansible_network_os: vyos.vyos.vyos
  
  tasks:
  - name: set dhcp server config
    vyos_config:
      save: yes
      lines:
        - "set service dhcp-server shared-network-name {{ dhcp_net }} authoritative"
        - "set service dhcp-server shared-network-name {{ dhcp_net }} subnet {{ lan_net }} default-router {{ blue_gtw }}"
        - "set service dhcp-server shared-network-name {{ dhcp_net }} subnet {{ lan_net }} domain-name {{ domain_name }}"
        - "set service dhcp-server shared-network-name {{ dhcp_net }} subnet {{ lan_net }} lease 86400"
        - "set service dhcp-server shared-network-name {{ dhcp_net }} subnet {{ lan_net }} name-server {{ nameserver }}"
        - "set service dhcp-server shared-network-name {{ dhcp_net }} subnet {{ lan_net }} range {{ dhcp_net }}--POOL start 10.0.5.75"
        - "set service dhcp-server shared-network-name {{ dhcp_net }} subnet {{ lan_net }} range {{ dhcp_net }}--POOL stop 10.0.5.125"
```

On my Xubuntu Mgmt01, I ran the following command to run the playbook:
```bash
ansible-playbook -i inventory.yml vyos-dhcp-deploy.yml -u vyos --ask-pass
```

Screenshots of successful vyos DHCP server and client receiving a DHCP IP can be seen below:

<img width="677" height="547" alt="image" src="https://github.com/user-attachments/assets/d620b892-bf83-43d7-bc56-15a47ca31e6b" />

<img width="689" height="329" alt="image" src="https://github.com/user-attachments/assets/b53887cd-c673-46c2-a909-19568e9276f2" />
