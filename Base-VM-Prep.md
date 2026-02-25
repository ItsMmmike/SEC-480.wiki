## VyOS Setup
> Configuration and commands used to setup a Vyos base VM
Grab Install ISO and upload to Hypervisor Datastore\
(Screenshot)

> [!Note]
> Vyos install ISOs can be found on their official website [here](https://vyos.net/get/nightly-builds/).

Create VM using the following specs

[1CPU, 2GB RAM, 8GB HDD - Thin Prov, VM Network]\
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

Finally take a "base" snapshot --> VM base image configuration complete!