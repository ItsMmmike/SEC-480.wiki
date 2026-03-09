## Install Git + VSCode
> Pre-Reqs for this milestone include the setup of our ESXi + Vcenter + Xubuntu Mgmt01 hosts, as well as the install of PowerShell 7 on Mgmt01.

For this milestone, we configure a new 480-Util PowerShell Module to help assist and automate tasks such as VM creation for our Range Deployments. However, before continuing with setup we will first need to an environment for developing out scripts.


### Git Install and Setup
```
# Update and Install Git
sudo apt update
sudo apt install git 

# Config Git + Add repo
git config --global user.name "username_here" 
git config --global user.email "email@email.com"
cd ~
git clone "https://github.com/itsmmmike/SEC-480.git"
ssh-keygen -t ed25519 -C "email@email.com"
cat ~/.ssh/id_ed25519.pub
```
Take output of `cat ~/.ssh/id_ed25519.pub` and copy your SSH pub key to GitHub: `Settings` > `SSH and GPG Keys` > `New SSH key` > Copy Pub Key Output + `Add SSH Key`

Verify that you can access your GitHub repo on Mgmt01:

```
# Change Directory into GitHub Repo Files and Send Test Commit
cd SEC-480
git remote set-url origin git@github.com:/itsmmmike/SEC-480.git
git add .
git commit -m "example commit message here"
git push
```

### VSCode Install:

```
# Install VSCode
sudo snap install code --classic

# Open VSCode
code
```

> [!Note]
> Make sure to add the PowerShell Extension to VSCode so that we can run testing withing the environment


## Creating a new PowerShell Module

Create directory for 480-utils module files
```
# Module initialization needs to be completed in PowerShell
pwsh

mkdir modules
cd ./modules/
mkdir 480-utils
cd ./480-utils/
```

Create Module File and Module Manifest
```
New-ModuleManifest -Path .\480-utils.psd1 -Author "itsmmmike" -RootModule '480-utils.psm1'
```

Create `480-utils.psm1` file + Push files and configs to GitHub Repo
```
touch 480-utils.psm1
exit
git add .
git commit -m "480-utils module ini" 
git push
```

### Adding Module to VSCode
> Pre-Reqs: VSCode is installed, PowerShell Module has been initialized/created, Powershell Extension has been added to VSCode

Once you reach this part of the setup, we need to add our custom PS Module to our VSCode script environment. In VSCode, open a new PowerShell terminal and navigate to your 480-utils file location. Then run the following commands:

```
# Installs PowerCLI for VSCode PS Terminal
Install-Module -Name VMware.PowerCLI -Scope CurrentUser

# Import PowerCLI Module
Import-Module -Name VMware.PowerCLI

# Add our custom module to VSCode PS Path
$env:PSModulePath = $env:PSModulePath + ":/home/mike-adm/Documents/SEC-480/Milestone5/modules" 

# Import Custom PS Module
Import-Module "/home/mike-adm/Documents/SEC-480/Milestone5/modules" -Force
```

(screenshots)