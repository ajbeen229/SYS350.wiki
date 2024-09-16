# Setup
1. Add DNS records for the nested machines!

    <img src=https://github.com/user-attachments/assets/8f2461c3-97b8-4603-9a36-2f5a10ce054c width=650>

2. Add ESXi autostart for the VMs in this order:
    ```
    1. Firewall (pfSense)
    2. Management
    3. Active Directory
    4. vCenter
    ```

    We can do this in the ESXi web console under **`Manage > System > Autostart`**

    <img src=https://github.com/user-attachments/assets/065e04f6-b0cb-4137-a3aa-f3f1c8e129a3 width=800>

3. Add new hosts for the virtual ESXi hosts

    ![{409A1675-4609-4CCA-8C8D-2D982433846D}](https://github.com/user-attachments/assets/82238b5e-79f1-4342-a7e4-5544053e13f1)
















