# Setting Up NFS

The first thing we need to do is create a new datastore, but instead of selecting the local option, we'll select NFS (Network File System):

<img src=https://github.com/user-attachments/assets/3de537b2-66c5-4655-bec3-d218caa2a715 width=700>

Then, we can set it by specifying the name, server address, and path within the server to be shared. We'll also set up which hosts can access the NFS datastore which in this case is just our one server.

![image](https://github.com/user-attachments/assets/f4cf3ad8-7ad8-4805-bb8e-0e777c28570c)

When all is said and done, we should have a connection to the NFS server and the path we specified earlier:

<img src=https://github.com/user-attachments/assets/f9567cae-3569-4cd7-bc46-79a5e8c3042f width=750>

We can also upload local files to the datastore for other users to access!

<img src=https://github.com/user-attachments/assets/cac5d013-df48-47ec-8c5d-9b0f74fcd7d9 width=750>

# Using NFS

Now that we know how to set up an NFS, we created another to store some VMs in.

<img src=https://github.com/user-attachments/assets/35cd4c77-487b-490e-90ce-b47c33bc3b79 width=750>

> As an example, we created a new VM from our Rocky template and selected our NFS datastore for the VM to use as its main storage.
![image](https://github.com/user-attachments/assets/b935ccda-acfc-4c75-8cda-1c6cf7f371b8)














