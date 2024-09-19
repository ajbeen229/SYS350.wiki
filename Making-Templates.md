# Setup

**1. In this case, the ISOs we needed for our VMs were on a separate server. We can either set the URL to pull from, or SSH into the ESXi box and `wget` the ISO manually:**

    This was done in a few steps:  
    ---
    ssh root@super OR ssh root@192.168.3.202
    cd /vmfs/volumes/<address of datastore 2>/ISOs
    wget 192.168.3.132/files/<ISO file>

![{8C762BD5-A78E-43B1-BE83-78E25432F9DE}](https://github.com/user-attachments/assets/80657fd6-0e3b-4a73-b816-11adb87314ae)

2. Now we can deploy a new VM normally with our local ISO file in datastore 2.
3. Install Perl + VMWare Tools
> _see [[Milestone 3 Tips and Reflection]] for help with VMWare tools_

# Templates and Cloning
1. For this section we configured DHCP so new boxes have the option
   * We need to set the range to 10.0.17.0/24  
   * With and exclusion range of 10.0.17.2-4 for our static boxes

![{B48B49F5-DDD4-4C2D-954C-DFAB77D897B5}](https://github.com/user-attachments/assets/ab3a23a0-0bca-4636-a7d3-62979467cb80)

2. Next, just right-click > Template > Convert to template!
3. Now we need to make a specification based on a template. A specification tells vCenter how to set up a VM for the first time.
   * Hamburger > Policies and Profiles > VM Customization Specifications
   * For the Ubuntu VM we set the hostname to _prompt user_ and everything else was default.

    <img src=https://github.com/user-attachments/assets/f315d71e-2860-41dd-9cec-f0a1aaf53599 width=800>

3. Now we can deploy a new VM from a template by right-clicking again and selecting New VM From Template. We can also use our new specification!

    <img src=https://github.com/user-attachments/assets/5412d919-5d48-4d05-b2f4-d93737530898 width=700>
    <img src=https://github.com/user-attachments/assets/2e3b196b-c981-4add-8cf4-d0092eecd895 width=700>

    > _We can also see evidence of this happening in the Tasks window in vCenter_

4. Now we can do the same exact thing for other ISOs!

    <img src=https://github.com/user-attachments/assets/207c1b3e-2d8e-41a0-9e3e-2d327e7d4105 width=700>



