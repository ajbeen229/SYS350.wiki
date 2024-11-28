## What is a linked clone?
> A linked clone is one that shares disk space with its parent and creates a differential disk to keep track of the changes, therefore saving disk space.

To start the process of creating a linked clone, we must:

1. Power off the base machine
2. Take a snapshot of said machine
3. Mark the parent disk as read-only. _Why?_

> <img src=https://github.com/user-attachments/assets/8968f8e3-f346-4930-813d-e2fba4b19c3d width=600>
>
> We mark the parent disk as read only because we don't want to make changes to it from our linked clone. Our new virtual machine should only to be able to write to its own disk to keep track of changes from the original disk, not _**make**_ changes to the original disk.

Next, we need to create a new VHDX from within the Hyper-V manager in order to create a differential disk. To do this, navigate to **`New >> Virtual Hard Disk`**. From here, we need to set three values: the **type** of disk, the **name** of the disk, and the **location** of the _parent_ disk.

> <img src=https://github.com/user-attachments/assets/ac21fbe1-a41e-4658-a4ee-770a1647fcec width=600>
>
> Notice the option to create a differencing disk

> <img src=https://github.com/user-attachments/assets/1921ea88-692a-4c36-9304-ef297a2b2f55 width=600>
>
> Here we can select the parent disk to be used as a base

Now, all we have to do is create a new virtual machine that uses our new linked disk as its main drive! **Don't forget to turn off Secure Boot for Linux systems!**

<img src=https://github.com/user-attachments/assets/35489035-f70e-40b7-8f46-ed103d82ee9a width=600>

<img src=https://github.com/user-attachments/assets/420940cf-c9f8-47f9-ad08-8578093481de width=800>

## Automation




![image](https://github.com/user-attachments/assets/b4f0cfce-dde7-4a31-aa17-902e7dc12901)
![image](https://github.com/user-attachments/assets/d42f7a58-dd4c-4b5f-b043-75e84f77ea3f)
![image](https://github.com/user-attachments/assets/9805e521-56dd-467a-ade2-cdc67e6c5158)
![image](https://github.com/user-attachments/assets/99a92879-a337-4238-b2b1-ebe19e1f520d)




















