## Setting up roles

To create a system using Role Based Access Control (RBAC), we need to first create the users and groups within our active directory. When the desired users and groups have been created, we can then use them within vCenter because it is part of the domain. To do so, navigate to any folder or VM within the inventory, select the permissions tab, and click 'add permission.'

> ![image](https://github.com/user-attachments/assets/0b6c4910-8b24-4c8e-be51-f4d383c1cdb2)  
> Here we can specify the source of the user or group we want to apply the permission to. In this case we want to select a group from our domain. Power users have more access and are able to do things like take snapshots and modify the machine in other ways.

A good way to test our permissions in this context is to log in as another user from an incognito window.

> ![image](https://github.com/user-attachments/assets/c9cb6d6e-aabf-4327-a378-278bfc6ab296)  
> As we can see here, the user Alice can only access the folder she has been assigned to so far

> ![image](https://github.com/user-attachments/assets/0a4972d8-67d0-419f-9fe3-dd5ba5d5b865)  
> We can also see that the user Bob has been restricted by only being administered to the **`Virtual Machine Console User`** group. This group is restricted in a way where users cannot modify the machine other than toggling the power.

---

## Cloning and Editing

We can also clone roles to have a template to work off of if we only want to change a couple things.

> ![image](https://github.com/user-attachments/assets/86c8ae4a-adc8-4304-a294-6d09fe9c45e0)  
> **`Hamburger > Administration > Roles > Clone/Edit`**

For instance, we might want to restrict a user to not allow them to switch off a certain set of VMs or just one. Either way, editing the permission is fairly straightforward (although a small window).

<img src=https://github.com/user-attachments/assets/fbef5821-8ea9-43dd-85e1-85295e26bd45 width=700>

Then we just set up the permission as we did earlier:

![image](https://github.com/user-attachments/assets/0ee68141-2bee-487f-859b-dc004ce013ee)

And now the restricted users group does not have access to power on or power off any virtual machine inside of the shared-vms folder:

![image](https://github.com/user-attachments/assets/f3fb3dd0-2f16-4762-943d-044d12489940)





