# Setting up our Domain Controller
## Prep
1. Create a new Windows Server 2019 VM in the ESXi host  
    `Always thin provisioned unless beefy, 2 CPUs, 8GB ram`
2. Follow the default configuration and make sure to select **`Desktop Experience`** for GUI interface
3. To create a clean base snapshot, **`CTRL+SHIFT+F3`** can be used to enter audit mode and sysprep the VM
4. Run **`sconfig`** in Powershell and apply updates, set timezone. Install VMWare tools.
5. Install SSH and Sysprep with this [handy script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) from SYS-480

## Configuration
1. Set IPv4 adapter settings to align with the network however you wish
    














