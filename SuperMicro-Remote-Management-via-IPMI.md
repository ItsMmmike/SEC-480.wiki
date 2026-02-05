## SuperMicro Remote Management via IPMI (iKVM/HTML5)
> Intelligent Platform Management Interface (IPMI) is a type of Out-Of-Band (OOB) management technology that is typically used to remotely manage Servers within a datacenter environment. 

* In this class, our SuperMicro Servers come installed with an RJ45 IPMI Port. This allows us to remotely install our ESXi Servers over the local network. 

<img width="792" height="801" alt="image" src="https://github.com/user-attachments/assets/d7a7dbc9-edd1-4246-99f2-cedf2f9b335a" />

> Screenshot of me accessing my SuperMicro Server via the IPMI Interface.

* For this Milestone, I used the Server's `iKVM/HTML5` Virtual Console Interface to help install ESXi onto the system. To access the Virtual Interface: `Login to the SuperMicro Server's IPMI` > Select `Remote Control` > Select `iKVM/HTML5` > Lastly, open a new instance of the `Virtual Web Interface`.

<img width="927" height="290" alt="image" src="https://github.com/user-attachments/assets/28e30bd1-5f9b-4c78-8282-3f4b8e5cf4db" />

<img width="766" height="566" alt="image" src="https://github.com/user-attachments/assets/66fd7641-63a6-4248-a917-04bd7a4b8c45" />

> Screenshots of me using the `iKVM/HTML5` interfaces to access my SuperMicro Server.

Additional Useful Features of the IPMI Web Interface include:
* Virtual Display + Keyboard
* Ability to remotely shutdown/restart the server (useful for loading boot ISOs)