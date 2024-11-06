OpenStack uses KVM which is built for Linux operating systems. Because of this, implementing a virtual Windows machine is much more complicated than it was in vCenter, and so we have to install third party dependencies to allow OpenStack to communicate and set up a Windows virtual environment.

## Dependencies

We first need the KVM based Virtual Machine Manager on our OpenStack box. This is going to help us configure our Windows image.

    sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
    sudo virt-manager

After it is done installing, we will have access to the manager:

![image](https://github.com/user-attachments/assets/1e55f9fe-4d2e-47af-afcc-da0c058add36)

[This](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-iso-29d9ec877a3b) is a great resource for preinstalling to drivers necessary to implement the Windows image in OpenStack through PowerISO. For the purposes of this lab, we will be doing this [manually](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632) to demonstrate the process.

1. In the Virtual Machine Manager, right-click KVM and select New >> Local Install Media.  
2. For **storage**, select `Select or create custom storage`  
  a. Here we will create the disk where Windows will install. Make sure to select the following options:  
    ```
    Disk size:      25 GB
    Disk Format:    Raw
    ```
  b. 















