# Installing VMWare Tools on Rocky Linux
This part gave me the most trouble and would not want to work for the longest time. Here's the steps to fully install VMWare Tools:

1. Mount the installer from vCenter and then within Rocky
   * _Make a new mount point in `/mnt`_

2. Copy the zipped file to `/tmp` 
3. Extract and run the Perl installer
4. There's a good chance it says **`vmtoolsd.service`** doesn't exist, SO:  

```
sudo dnf install open-vm-tools
sudo shutdown -r now
systemctl status vmtoolsd
systemctl start vmtoolsd
systemctl enable vmtoolsd
```
> _This will manually install vmtoolsd as a service because for some reason it was missing when it installed_

5. Huzzah!

# Reflection
As mentioned above, installing VMWare tools was the hardest part of this lab, everything else was fairly straightforward. When installing on Ubuntu, you have to extract it with **`unzip`** (which is a new tool I've learned of in the past few days).

I also learned the difference between a template and a specification. A template specifies what is installed on the operating and what settings every VM comes with. A specification, however, applies when setting up the VM in vCenter and how vCenter interacts with the VM such as setting hostname and IP.

All in all, great lab to continue to the learn the ins and outs of vCenter as a whole!






