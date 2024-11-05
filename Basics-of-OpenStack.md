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
    
    --disk-format    qcow2 is a Qemu emulation format
    --min-disk       in gigabytes
    --min-ram        in megabytes
    --private        make the image only accessible to the user that created it

Additionally, we can create **[flavors](https://docs.openstack.org/python-openstackclient/pike/cli/command-objects/flavor.html)** to apply to instances to customize their virtual resources:

    microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myFlavor
    microstack.openstack flavor list

Both of these actions can also be done in the dashboard by navigating to `Admin > Compute > Images/Flavors > Create <object>`

## Identities
### Domains, Users, Groups, and Roles

We can create our own domains within MicroStack:

    microstack.openstack domain create --description "Put something here" <domainName>

> _Sometimes the description can cause an error for some reason, it is ok to omit_

We can also create users and add them to a domain or group:

    microstack.openstack user create --domain <domainName> --password <password> <username>
    microstack.openstack group add user --group-domain <domainName> --user-domain <domainName> <groupName> <userName>

All of these commands can also be done in the GUI interface by selecting their respective categories.

### Multi-Tenancy

Multi-tenancy refers to the configuration of resources being accessed by different objects simultaneously while still independent of each other. Some resources are global, such as public images and flavors, while others or specific to each tenant, such as SSH key pairs. Global resources are shared across all domains and are managed with an _**admin**_ role, and Tenant resources are limited to one domain and are managed with the _**member**_ role.

### Networks

Virtual networks in OpenStack are very similar to a physical network. They have different networks, subnets, routers, public IP addresses (floating IPs),  and security groups. We can view the network topology by navigating to `Project > Network > Network Topology` 

To create a network:

    microstack.openstack network create <networkName>

To create a subnet:

    microstack.openstack subnet create --network <networkName> --subnet-range 192.168.0.0/24 --allocation-pool start=<startingIP> end=<endingIP> --dns-nameserver <dnsIP> <subnetName>

To create and configure a router:

    microstack.openstack router create <routerName>
    microstack.openstack router set --external-gateway external-network <routerName> // just sets the gateway to the external network
    microstack.openstack router add subnet <routerName> <subnetName>

To create a floating IP:

    microstack.openstack floating ip create external-network

To create and manage security groups:

    microstack.openstack security group create <securityGroupName>
    microstack.openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress <groupName>

    --remote-ip    specified as zeroes here to indicate any IP
    --dst-port     typically a range which calls for the ':' character
    --ingress      incoming traffic
    --egress       outgoing traffic

And of course, all of this can also be done from the GUI interface from the respective locations.

### Instances

Instances are the virtual machines of OpenStack.

To create an instance from the client:

    microstack.openstack server create --flavor <flavorName> --image <imageName> --network <networkName> --key-name <keyPairName> --min 2 --max 2 <instanceName>

    --min    minimum number of instances to create
    --max    maximum number of instances to create

> _The min and max values specify the number of instances to create and subsequently append a number to the end of the instance name._

When attempting to connect to an instance that we've created, SSH will not work unless we attach a security group with the permissions to do so such as the one mentioned above in _Networks_:

    microstack.openstack server add security group <instanceName> <securityGroupName>















