# Prep
1. On the Mgmt box, we need to change the IPv4 settings to use our DC for DNS
2. Make sure time server is synced between clients by setting up in ESXi host
    
    <img src=https://github.com/user-attachments/assets/4cab3c40-3df9-4b83-bf7d-22c2e1800eee width = 800>

3. Mount the VCSA ISO to the Mgmt box and run the installer  
    Installer is found in `/media/user/VMWare VCSA/vcsa-ui-installer/lin64`

# Install
1. Follow the instructions to install vCenter. This is what the host summary should look like

    ![image](https://github.com/user-attachments/assets/c556e2ab-466e-49bb-98e0-87039a42146a)

2. Create a default vCenter domain admin. `administrator@vsphere.local` is a good default
3. **Don't forget the passwords!**

# Configure
1. First we need to make sure vCenter is up to date. To access the management console for this, we use port 5480:

    <img src=https://github.com/user-attachments/assets/bd490b49-605a-424a-b029-e4d84cbbceb9 width=700>

2. Next, we can start managing our VMs! Start by creating a **datacenter** under the first vCenter tab in the **inventory**.
3. Then, we can link our ESXi host to this datacenter so we can see our lovely VMs.
4. Finally, license, license, license.
    > **`Administration > Licenses > Add`**

    ![image](https://github.com/user-attachments/assets/cece9da6-ea76-4b86-acae-6394ba9cb953)

    > **Assign the licenses**

    <img src=https://github.com/user-attachments/assets/0084f967-7c12-435f-a73a-727baba104fb height=250>
    <img src=https://github.com/user-attachments/assets/8e72c64d-e6f1-4cb9-b61c-d6436ff43eab height=250>










