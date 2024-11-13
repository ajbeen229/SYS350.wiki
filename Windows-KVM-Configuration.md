OpenStack uses KVM which is built for Linux operating systems. Because of this, implementing a virtual Windows machine is much more complicated than it was in vCenter, and so we have to install third party dependencies to allow OpenStack to communicate and set up a Windows virtual environment.

## Dependencies and Setup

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
> _Both the Windows Server ISO and the VirtIO drivers ISO need to be in the directory **`var/lib/libvirt/images`** in order for VMM to see them and perform the installation properly_

3. Next we need to select 'Customize configuration before install' so we can choose the following options:  
  a. The first CDROM is for the base image and the disk bus should be set to **`VirtIO`**  
  b. We can add a second CDROM for the [VirtIO drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.262-2/) with the disk bus set to VirtIO again

    <img src=https://github.com/user-attachments/assets/38eec0a2-1e98-4ce6-b86f-de93dd89a313 height=300>

    <img src=https://github.com/user-attachments/assets/fed16022-60dc-42fb-b6d0-6357c6f79e27 height=300>

4. Start installing windows, when it asks for a disk select 'load drivers' and choose **`2k19`**  
5. Set admin password, `sconfig` settings, install VirtIO drivers and Qemu agent from CDROM device, and run Cloudbase-Init from [here](https://cloudbase.it/cloudbase-init/)  
    > _This tool allows us to sysprep in a way that allows OpenStack to perform provisioning on deployed instances of the image_  

## Openstack Setup

Before we import our image and create an instance, we should set up a new network, keypair, and security group for it.

### Network

    microstack.openstack network create <networkName>
    microstack.openstack subnet create --network <networkName> --subnet-range <IP/CIDR> --dhcp --gateway <IP> <subnetName>
    microstack.openstack router add subnet <routerName> <subnetName>


### Keypair
This is preferably done in the GUI because Openstack has been funky with not syncing between web interface and client interface. Navigate to Project >> Key Pairs >> Create Key Pair >> SSH and name it something memorable.

### Security Group

    microstack.openstack security group create <groupName>
    microstack.openstack security group rule create --protocol icmp --ethertype IPv4 --ingress SYS350
    microstack.openstack security group rule create --dst-port 22:22 --protocol tcp --ethertype IPv4 --ingress SYS350
    microstack.openstack security group rule create --dst-port 3389:3389 --protocol tcp --ethertype IPv4 --ingress SYS350


### Floating IP

    microstack.openstack --insecure floating ip create external

    --insecure    allow connection to the OpenStack server while bypassing authentication


### Flavor

    microstack.openstack flavor create -- ram 4096 --disk 30 --vcpus 2 <flavorName>

Now we just need to copy the image that we created and sysprepped with VMM and move it to somewhere more accessibly for OpenStack (somewhere like the desktop). If this still causes issues, change the ownership of the image so OpenStack can access it and import the image:

    microstack.openstack image create --disk-format raw --min-disk 0 --min-ram 0 --file <pathToImage> --public <imageName>

## Launch and Configuration

Launch a new instance from the image we just created, then add the security group and floating IP to it:

    microstack.openstack --insecure server cretae --flavor <flavorName> --image <imageName> --network <networkName> --key-name <keyName> <instanceName>
    microstack.openstack --insecure server add security group <serverName> <groupName>
    microstack.openstack --insecure serer add floating ip <serverName> <IP>

> If adding the security group does not work, grab its ID and replace `<groupName>` with `<groupID>`

After these steps are completed, we should see our instance in OpenStack with our configuration!

<img src=https://github.com/user-attachments/assets/26329c27-ee13-4f42-b53d-fdb75a4f6c99 width=900>

## Testing

If everything was set up correctly, we should be able to ping the Windows Server machine through it's floating IP:

<img src=https://github.com/user-attachments/assets/ad146b86-e43b-4c7e-b497-7359838b6acf height=500>

> If this does not work, add a new firewall rule on the server itself to allow ICMP requests.

We should also be able to RDP into the instance with any RDP tool, but in this case we used Remmina:

    sudo apt install remmina

![image](https://github.com/user-attachments/assets/25b43ac6-9561-4bf0-95c7-c455fd72b33e)

**And we're done!**




















