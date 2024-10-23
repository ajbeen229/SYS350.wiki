## Setup
First, we need to install an Ubuntu-based operating system for this portion of the semester to run smoothly. We chose Xubuntu.

We also need to install Chrome Remote Desktop because unlike ESXi, Xubuntu is not hosting a web service for us to connect to. This is what the CRD banner should look like when fully set up:

![{32CAAB38-5DB3-4A1D-8B42-EE6FD9EF3186}](https://github.com/user-attachments/assets/922c57cf-a425-49b0-966d-78d15afd5698)

## Installation

Since we only have one server to work with, we'll be installing MicroStack which supports single node deployment unlike the full OpenStack experience.

    sudo snap install microstack --devmode --beta
    sudo microstack init --auto --control

> This will take about 15-20 minutes to fully initialize

## Testing

Next, we need to login to the web UI at `10.20.20.1` with the username `admin` and the password accessed by:

    sudo snap get microstack config.credentials.keystone-password

This is our GUI landing page where we can see our resources.

<img src=https://github.com/user-attachments/assets/1b9c00ac-76e6-4df9-a00b-8ac3100b7ad3 width=900>

To create a new VM, we must do it from the command line. VMs in MicroStack are called **_Instances_**

    microstack launch cirros --name test

> *CirrOS is a lightweight operating system that is preinstalled with MicroStack that is easy to use for testing purposes.*

Now we can access our new instance using SSH:

    ssh -i /home/deployer/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.223

<img src=https://github.com/user-attachments/assets/1616ccea-92fd-42b5-8ee4-c0d9ae02860d width=900>

