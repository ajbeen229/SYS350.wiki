## Services

### Listing the services of MicroStack

    microstack.openstack catalog list

Should look something like the screenshot below.
> Each endpoint provides access to different parts of OpenStack, but most importantly **internal** provides access to other services.

<img src=https://github.com/user-attachments/assets/2e69c5fa-2084-4faf-b0ec-bc67c3efa33b width=700>

### Keystone - Identity

    microstack.openstack user list

**Keystone** is the identity service used in OpenStack, so it manages services like Active Directory and user accounts.

![{A8EBE311-4074-46A7-A731-7B280329C960}](https://github.com/user-attachments/assets/2e90d4e6-7306-4328-9b6a-4969e211182c)

### Glance - Images

    microstack.openstack image list

**Glance** manages the catalogue of cloud images that can be used to deploy instances (virtual machines).

![{64660447-EAEB-40D9-9F8C-C2F07D670C44}](https://github.com/user-attachments/assets/a0d16be6-0919-4c77-907e-d962517b8eb0)

### Neutron - Network

    microstack.openstack network list

**Neutron** is the network service. It manages subnets, routers, and security groups, as well as other similar resources.

![{A97B7D25-FB24-45A6-8F76-ADB42D86B0CD}](https://github.com/user-attachments/assets/77583650-6643-44b7-bed2-9665e83c4ffa)

### Nova - Computes

    microstack.openstack hypervisor list

**Nova** is the compute service and is responsible for managing instances (virtual machines).

![{C247ACC2-10F4-4F09-9E40-C8DDCA02E492}](https://github.com/user-attachments/assets/3e278339-a7f6-4f4c-b463-c93e18f9f824)
> _This is an example output listing the current hypervisors, not instances._

### Cinder - Storage

**Cinder** is the name of the storage service for OpenStack.













