## Installation and Setup

For this lab, we installed Windows Datacenter Server 2019 on our Supermicro servers. To install Hyper-V, navigate to:

    Manage >> Add Roles and Features >> Features >> Hyper-V

**Before setting up Hyper-V**, make sure to set the ethernet adapter properties to the WAN subnet. This will allow the Hyper-V virtual switches to copy and align the virtual networks we'll create with the physical one. As for creating those virtual switches, open the Hyper-V Manager, then Virtual Switch Manager, then configure an external virtual switch for the WAN:

> ![image](https://github.com/user-attachments/assets/f620277f-ae41-4fcf-aa19-d0bdb879dfe8)  
> In this instance, we need to ensure the physical NIC we are connecting to for the WAN switch aligns with the one we already set up an IP for. In this case, it was 'Connection #2.' This can be found by hovering over the ethernet adapter in Control Panel.

We also need to create an switch for our internal network. Follow the same process, but this time select 'Internal' without the need to select a connection. (This connection can be seen in the screenshot above as it was taken after this whole process). Also, **Enable RDP** and **Check Time zone** (`sconfig`). Server manager should look something like this when configured properly:

> ![image](https://github.com/user-attachments/assets/0a17faa7-db33-44dc-a3d6-e471574ebf8e)
> Notice the RDP + Time zone change, as well as vEthernet Adapters from Hyper-V setup.

We can also install a nifty tool called Windows Admin Center, which provides extra functionality for administering Windows environments (as in the name). It is a simple download and install from [aka.ms/WACDownload](aka.ms/WACDownload) (<- direct download link). It should look like the screenshot below when set up. A different port may be specified when connecting, but in this case the installation went with `localhost:443` as the address.

![image](https://github.com/user-attachments/assets/fc7cad2f-12cf-4769-94b4-4a2cf6bf370e)

## Virtual Machines

Next, we need to install pfSense as our firewall and gateway between the inside and outside world, and a box on the inside to show connectivity.

1. Download an ISO file for pfSense and Windows 10/11
2. Select New >> Virtual Machine and configure most defaults, ensuring secure boot is disabled and the box has two interfaces for WAN and LAN
3. Do the same for Windows, except secure boot is one with only one interface (LAN)  
  a. Also make sure, if installing windows 11, to give the box enough resources to run  
4. End result should look like this:

    ![image](https://github.com/user-attachments/assets/313b2b67-52b2-494b-b5a0-aa936072a848)

Now, as for configuring the firewall, head into pfSense, assign the interfaces to the order they are assigned in Hyper-V settings, and give them IP addresses. The WAN IP address is unique but the gateway is the same as before. The LAN address is whatever you want to make it. In this instance, I used a static IP for LAN which worked better than using DHCP.

For example:
| Server | pfSense WAN | pfSense Gateway | pfSense LAN | Windows Box |
|:---:|:---:|:---:|:---:|:---:|
| `192.168.3.202` | `192.168.3.12` | `192.168.3.250` | `10.0.5.2` | `10.0.5.10` |

Next, we need to install Windows to be able to access the pfSense GUI. Install as normal, and when prompted to connect to a network (and if one isn't available which is likely), hit Shift+F10 and enter the command:

    OOBE\BYPASSNRO

> This will bypass the network section altogether and allow us to continue.

1. When in the Windows box, enter the IP of the firewall into a browser and follow the wizard to set up the rest of the firewall. Make sure to **uncheck the RFC1918 box** to allow connectivity to the internet. _This will cause issues if not set._  
2. Next, set the ethernet adapter settings and assign an IP within the subnet defined in pfSense. Set the DNS to `1.1.1.1`.

    ![image](https://github.com/user-attachments/assets/6a026753-dd5d-4fe7-aab7-d7fbfbfd6252)


If done correctly, we should be able to access the internet from the Windows box!

<img src=https://github.com/user-attachments/assets/f7b20ec9-1c3d-413d-a7cf-bd51ed296de1 width=500>







