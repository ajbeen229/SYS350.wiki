## Images and Flavors

Create an image:

    microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file <imageFile> --private <imageName>
    
    disk-format    qcow2 is a Qemu emulation format
    min-disk       in gigabytes
    min-ram        in megabytes
    private        make the image only accessible to the user that created it

A **flavor** is a way to customize an image with certain settings built in:

    microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 <flavorName>

![image](https://github.com/user-attachments/assets/2d084526-6835-4c3c-954c-ff13516b82c8)

## Identities

A domain in OpenStack is really just a container to help keep things organized. _Not like an AD domain_

    microstack.openstack domain create --description "MyDomain" <domainName>













