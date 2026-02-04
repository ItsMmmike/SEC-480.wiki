# Overview
For this milestone we install and configure networking for our ESXi Server. In this class we will use VMware ESXi v8.0.0 to learn how to setup and configure scrips and automation to handle a variety of virtual environment management tasks.

> The setup is similar to the environment used in SYS-350 Enterprise Virtualization, so much of the existing documentation from my [previous tech journal](https://github.com/ItsMmmike/SYS-350/wiki/Milestone-1---Hypervisor-Setup) can be applied here.

## Guide Pages:
* [[SuperMicro Remote Management via IPMI]]
* [[Installing ESXi onto a SuperMicro Server]]
* [[ESXi Host Configuration]]
* [[VM Configuration]]

## Reflection:
Overall, I found this milestone activity to be fairly straight forward. This setup was similar to the environment that we used in SYS-350 Enterprise Virtualization with the main difference was that we are using VyOS for our internal router/firewall instead of PfSense. Since the setup for the firewall here was standard (WAN + LAN Networks, DNS Forwarding, NAT - Port Address Translation) I was able to use a script to complete most of the configuration here which is further detailed in my VM Configuration notes.

***
## Deliverables
Deliverable #1.1 - Screenshot of my Mgmt01 host running tracepath to `champlain[.]edu`, displaying the first 4 hops and showing IPs.\
<img width="558" height="153" alt="image" src="https://github.com/user-attachments/assets/600be857-3e75-4cd9-bbbb-0df41ec303d1" />

Deliverable #1.2 - Screenshot of my named user and Mgmt01 successfully browsing to `champlain[.]edu`.\
<img width="646" height="664" alt="image" src="https://github.com/user-attachments/assets/3de19fd0-d68a-4d32-9358-0bf7249d2b95" />

Deliverable #1.3 - Screenshot of Mgmt01 showing that it's IP configuration used for this environment.\
<img width="815" height="303" alt="image" src="https://github.com/user-attachments/assets/38e572f0-971c-4c4f-b312-111139b9fe92" />

