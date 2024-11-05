### Adding a User

Under the Identity dropdown in the dashboard, select Users > Create a User on the right hand side. This will bring up a form to create a new user with several options including:

| Domain | Username | Password | Description | Project |
| --- | --- | --- | --- | --- |

<img src=https://github.com/user-attachments/assets/6a93fab3-f07f-457a-ab35-501184857988 width=900>

The result should allow us to log in with the newly created user:

![image](https://github.com/user-attachments/assets/b136d69e-7a20-425b-a091-2b4b6901cb30)

### Instance Templates and Flavors

To add an image, we can run the following command:

    microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file <imageFile> --private <imageName>
    
    disk-format    qcow2 is a Qemu emulation format
    min-disk       in gigabytes
    min-ram        in megabytes
    private        make the image only accessible to the user that created it

Additionally, we can create **[flavors](https://docs.openstack.org/python-openstackclient/pike/cli/command-objects/flavor.html)** to apply to instances to customize their virtual resources:

    microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myFlavor
    microstack.openstack flavor list

Both of these actions can also be done in the dashboard by navigating to `Admin > Compute > Images/Flavors > Create <object>`

## Identities
### Domains, Users, Groups, and Roles

We can create our own domains within MicroStack:

    microstack.openstack domain create --description "Put something here" <domainName>
    microstack.openstack
> _Sometimes the description can cause an error for some reason, it is ok to omit_

We can also create users and add them to a domain or group:

    microstack.openstack user create --domain <domainName> --password <password> <username>
    














