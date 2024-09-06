## Setting up pfSense Firewall
1. Start by creating a VM from the Virtual Machines tab and give it the proper settings  
    > This includes telling the VM which OS is going to be running.
    ![image](https://github.com/user-attachments/assets/6453b029-734f-4f3c-a430-b394bee2e725)

    > As well as specifying how much of each resource to allocate and which OS to install with the ISO file. Make sure to use **thin provisioning**
    ![image](https://github.com/user-attachments/assets/1c2f6601-ddde-409b-a278-429dee713121)

2. When pfSense first boots, there is an options screen where we can set the WAN and LAN IPs. Configure them based on network architecture.

    ![image](https://github.com/user-attachments/assets/3dde25d2-b1af-4aaa-8f6f-1e8287d831ce)

3. Check out _**Setting up Management VM**_ before continuing to finish firewall setup via GUI
4. Go through the pfSense GUI wizard by connecting to the IP we set in step 2. Change the hostname, domain, DNS, admin password, and RFC1918 checkbox to ensure WAN connectivity.
5. When everything is all set up, the Management console should have access to the outside world via the pfSense firewall as shown here:

    ![image](https://github.com/user-attachments/assets/8a7d5976-2c78-4da6-a6ab-d544cbc576ef)


## Setting up Management VM
1. Just like before, create a new VM with the desired settings
    - For this VM, it was set up with 2 CPUs, 5GB RAM, 30GB Thin disk, and xubuntu ISO
2. Follow the instructions on screen to install xubuntu. **Minimal installation** recommended.

    ![image](https://github.com/user-attachments/assets/c1928601-ffb3-4b10-ab3a-8966a474cc01)

3. After installation make sure to remove the ISO from the cdrom so it doesn't take up more space

    ![image](https://github.com/user-attachments/assets/7b4cc9f1-e4dd-4eb5-a495-ec178c1929b6)

4. If unable to use `ifconfig` to set static IP, use the GUI in the top right of xubuntu as seen here

    ![image](https://github.com/user-attachments/assets/7add9166-12e1-4d92-9308-ffad39e5b4f6)


