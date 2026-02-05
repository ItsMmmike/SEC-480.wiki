# Description
For this milestone, I will configure a new VyOS VM which will server as my internal Firewall/Router within my ESXi environment. Additionally I will setup a Xubuntu Management Box which will be used for remote management.

## SEC-480 FW01 - VyOS Config
<img width="722" height="220" alt="image" src="https://github.com/user-attachments/assets/3ae85d69-905f-487f-a11f-ff3e94247c6e" />

For this installation, I used the following specs for the new VM deployment:

* Name: `FW01-480`
* 1 CPU
* 2GB RAM
* 8GB Storage (Thin Provision)
* NET-Adapter_1: (VM Network)
* NET-Adapter_2: (Internal-Net)
* CD/ROM: "vyos-rolling-latest.iso"

### Install OS + Configure Admin User
To install the OS, run the following command:
```bash
# Installs VyOS From Live Boot
install image
```

From here, you will get prompted to setup an admin user and then reboot when complete. Following the install, remove the install ISO and reboot.

### Initial Network Configuration
> Login to FW01-480 Vyos and run the following commands to setup basic networking

This overviews my process for setting up basic networking and running a script to auto configure the rest of my VyOS router

```bash
# Basic Vyos Network Config
config
set interfaces ethernet eth0 address 192.168.3.31/24 # Set up IP
set protocols static route 0.0.0.0/0 next-hop 192.168.3.250 # Default Gateway
set system name-server 192.168.4.4 # Configure upstream DNS

# Save Configuration
commit
save

# Return to standard mode
exit # Needed to run next section's scripts properly
```

From here, verify that you have internet access by successfully running:
`ping google.com`

### Run FW01-480 Config Script
> Here I download and run a Custom Script to setup the necessary networking used for deployment of my SEC-480 FW01.

In order to configure my FW01-480 Vyos system, I ran the following commands on the system (using standard mode):

```bash
# Download Network Config Script
wget -P /home/vyos/ "https://raw.githubusercontent.com/ItsMmmike/SEC-480/refs/heads/main/Milestone/FW01-480.sh"

# Run Script
bash /home/vyos/FW01-480.sh

```

> [!NOTE]
> Make sure that you are running the script in `$ - Standard Mode` as using the script in `# - Config mode` can cause the script to break!

### Verify FW01 Functionality
Again you should verify that you have internet access by successfully running:
`ping google.com`

## SEC-480 Mgmt01 - Xubuntu Config
<img width="814" height="532" alt="image" src="https://github.com/user-attachments/assets/d87a596a-f7bc-401c-82b3-37ca04af8fb6" />

The following specs were used for the deployment of the Mgmt01 VM:

Name: `Mgmt01-480`
* 2 CPU
* 4GB RAM
* 32GB Storage (Thin Provision)
* NET-Adapter_1: (VM Network) --> Switch over to (Internal-Net) after completing basic config
* CD/ROM: "xubuntu-25.04-desktop-amd64.iso"
