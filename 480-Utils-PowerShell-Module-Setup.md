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
info goes here


(screenshots)