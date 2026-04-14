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


