# SSO!

1. First step of SSO is joining vCenter to our domain. It is very easy.
    > **`Administration > Single Sign On > Configuration > Join AD`**
    <img src=https://github.com/user-attachments/assets/28d104cf-41f0-4b9a-b2bd-fab263b65587 width=650>

2. Reboot the vCenter server and add an identity source. This tell vCenter where to find credentials for us to log in with.

    ![image](https://github.com/user-attachments/assets/2f9541a7-e538-4bd0-9f8c-2ee86f135dee)

3. Now all we have to do is add our Domain Admins group to the vCenter Admins group!

    ![image](https://github.com/user-attachments/assets/ecf570ba-3a35-472d-843d-374ae990d05c)

4. Voila!

    ![image](https://github.com/user-attachments/assets/3c8c25a8-cf82-498a-9330-a75f9c23e7e4)



