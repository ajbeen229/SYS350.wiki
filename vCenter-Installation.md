# Prep
1. On the Mgmt box, we need to change the IPv4 settings to use our DC for DNS
2. Make sure time server is synced between clients by setting up in ESXi host
    
    ![image](https://github.com/user-attachments/assets/4cab3c40-3df9-4b83-bf7d-22c2e1800eee)

3. Mount the VCSA ISO to the Mgmt box and run the installer  
    Installer is found in `/media/user/VMWare VCSA/vcsa-ui-installer/lin64`

# Installation
1. Follow the instructions to install vCenter. This is what the host summary should look like

    ![image](https://github.com/user-attachments/assets/c556e2ab-466e-49bb-98e0-87039a42146a)

2. Create a default vCenter domain admin. `administrator@vsphere.local` is a good default

# Update