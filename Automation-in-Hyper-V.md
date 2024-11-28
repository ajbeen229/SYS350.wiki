## Automation

After everything we completed in the previous section, we can now complete in Powershell! First, lets start off with some basic commands:

### Stopping a running virtual machine
<img src=https://github.com/user-attachments/assets/b4f0cfce-dde7-4a31-aa17-902e7dc12901 width=450>

### Creating a checkpoint for a virtual machine (after stopping)
<img src=https://github.com/user-attachments/assets/d42f7a58-dd4c-4b5f-b043-75e84f77ea3f width=550>

### Starting a virtual machine
<img src=https://github.com/user-attachments/assets/9805e521-56dd-467a-ade2-cdc67e6c5158 width=450>

### Switching a virtual machine's network adapter  
> <img src=https://github.com/user-attachments/assets/99a92879-a337-4238-b2b1-ebe19e1f520d width=600>
>
> This can also be done in one line using `Connect-VMNetworkAdapter -VMName "<name>" -SwitchName "<switchName>"`, just wanted to show a different way of approaching these tasks through more modularity

---

Getting into the weeds a little bit, we can also create a linked clone using Powershell. For this lab, I manually downloaded a Rocky 9 ISO and created a base virtual machine that I could work off of. While that could be done using a script as well, I figured that was not the point here. To create a linked clone from a preexisting base VM, follow these steps:

### Set as read-only
> <img src=https://github.com/user-attachments/assets/4f74abb7-3d46-4923-b08b-4d34ea6e386e width=500>
>
> First, we can set the base VHD as read-only to ensure no changes are made by the clone

### Create a differential disk
> <img src=https://github.com/user-attachments/assets/6bc165a5-3fcc-40c8-82e4-9e9407d8440e width=500>
>
> Here, we create a new VHDX with its size being differential to the parent disk that we just set as read-only. This new disk will only track and store changes from the parent disk

### Create the VM
> <img src=https://github.com/user-attachments/assets/4f930f04-6adf-4496-a886-3dce86c814c7 width=500>
>
> This creates our new virtual machine. Ensure the VHDPath variable is set to the VHD that we just created as a differential disk.  
> The second command makes sure secure boot is off (for Linux-based operating systems).

Now we have a linked clone!

![image](https://github.com/user-attachments/assets/9cb61e28-492c-430a-b16c-92ee977c6fb5)





















