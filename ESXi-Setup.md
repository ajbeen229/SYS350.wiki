## Using Rufus
1. Download an ISO for the version of ESXi you wish you use
2. Specify the device to format and the ISO file you downloaded, as seen here:

    ![image](https://github.com/user-attachments/assets/e4668a93-eb1e-48ca-86a1-90caf47fdd18)

3. Hit Start and watch it format the drive with your bootable media!

***

## Setting Up ESXi
1. Connect to the SuperMicro management console using the IPMI interface that is set up and log in with creds
    > In this case, the IP is `192.168.3.152`
2. To see and use the virtual screen from the SuperMicro, select the **iKVM option** under remote control

    ![image](https://github.com/user-attachments/assets/68da46b0-5845-4dca-8dd9-61326768dd6d)

3. Change the boot device in BIOS and install media to the **smaller drive**
4. Create a password for root and _**remember it**_
5. Set up a static IP, subnet, gateway, DNS and hostname for vSphere

    ![image](https://github.com/user-attachments/assets/436274c5-a7d5-42d4-a0ef-662f69e75fe5)

    ![image](https://github.com/user-attachments/assets/870fecfc-0483-4c51-9df5-9df2b97c30a2)

6. Log in to vSphere!

    ![image](https://github.com/user-attachments/assets/4786b586-2c88-4a31-9b9e-dfce4444bbf8)











