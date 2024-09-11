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
2. Add ADDS and DNS
3. Add a new forest with a good domain name

    ![image](https://github.com/user-attachments/assets/44df7bb0-928d-420f-902c-6a8937b47af4)

4. Create a new user part of the Domains Admins and Enterprise Admins groups
5. Create DNS records for VMs
    > **Including a reverse PTR for DC!**  
    > Quick refresher for adding a reverse lookup zone 

    ![image](https://github.com/user-attachments/assets/cf28f747-0b52-46fe-9e31-7e13d0f28594)
6. After all is said and done, we should be able to SSH into the DC box and retrieve the DNs records that we set up:

    ![image](https://github.com/user-attachments/assets/afba6d9d-4d28-4952-9849-3b05adc06e60)






    














