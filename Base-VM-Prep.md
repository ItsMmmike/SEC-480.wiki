## VyOS Setup
> Configuration and commands used to setup a Vyos Base VM
Grab Install ISO and upload to Hypervisor Datastore\
(Screenshot)

> [!Note]
> Vyos install ISOs can be found on their official website [here](https://vyos.net/get/nightly-builds/).

Create VM using the following specs

[1CPU, 2GB RAM, 8GB HDD - Thin Prov, 2 Net Adapters on "VM Network"]\
(Screenshot)

Once you boot up your VM with the vyos ISO, we will need to install the OS. This can be done with the following command below:

`install image`

> [!Note]
> Default creds for Vyos is `vyos | vyos`

After starting the install command, proceed through the installation prompts (most defaults work fine here)\

Following the install and system reboot, run the following commands to prep your vyos base image:

```bash
configure
set service ssh listen-address 0.0.0.0
set interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit
save
exit
shutdown -h now
```

Once these commands are completed, set VM CDROM to Client Device

<img width="803" height="611" alt="image" src="https://github.com/user-attachments/assets/b8ff724f-e538-4986-aec6-7286b242d7a5" />

Finally take a "base" snapshot --> VM base image configuration complete!

<img width="476" height="355" alt="image" src="https://github.com/user-attachments/assets/08e8a5aa-4a14-420f-aac6-63e18a84eb7b" />

## Ubuntu Server Setup
> Configuration and commands used to setup a Ubuntu Server 25.10 Base VM

Grab Install ISO and upload to Hypervisor Datastore\
(Screenshot)

> [!Note]
> Vyos install ISOs can be found on their official website [here](https://vyos.net/get/nightly-builds/).

Create VM using the following specs

[2CPU, 2GB RAM, 8GB HDD - Thin Prov, Net Adapter on "VM Network"]\
(Screenshot)

For initial setup, you can mostly use default settings here and configure the base user

Also install the OpenSSH server

<img width="823" height="282" alt="image" src="https://github.com/user-attachments/assets/50c3b56c-ca0b-4fc7-860b-07471ab531c4" />

Following the OS Install, run the following commands to prep the Base VM Image:

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

Run the following script to complete the remainder of the Base Image creation --> [Here](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh)

```bash
# Grab the setup script
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh

# Run setup script
sudo bash ubuntu-srv.sh
```

## Xubuntu Server Setup
> Configuration and commands used to setup a Xubuntu 25.04 Base VM
