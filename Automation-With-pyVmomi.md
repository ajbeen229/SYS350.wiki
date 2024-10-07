### [Video Demo](https://drive.google.com/file/d/1zK1uNVWJU0cVAku4NfpAhE9GLHDqUc7Y/view?usp=sharing)

### [VMWare vSphere API Reference](https://vdc-repo.vmware.com/vmwb-repository/dcr-public/d1902b0e-d479-46bf-8ac9-cee0e31e8ec0/07ce8dbd-db48-4261-9b8f-c6d3ad8ba472/index.html)

# Connecting to vCenter

Now that we have pyVmomi installed, we are ready to begin using it in our scripts. Before we do anything we have to connect to vCenter first:
```
import getpass
from pyVim.connect import SmartConnect
import ssl

passwd = getpass.getpass()
s = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
s.verify_mode = ssl.CERT_NONE
si = SmartConnect(host="vcenter.alex.local", user="alex-adm@alex.local", pwd = passwd, sslContext = s)
```

This code will record your password confidentially, then set the SSL context to the correct version. Then, we use the built-in function from pyvim called **SmartConnect** to connect to vCenter using our hostname, username, password, and SSL context. Whenever this file is imported it will prompt for a password and connect to vCenter.

# Utilities
> _The first line in most functions contains `vcenter.si` which makes our connection, "si" stands for Service Instance_  
> _This line also contains the function `RetrieveContent()` which allows us access to all of the content and methods from vCenter_
### [Information About vCenter](https://github.com/ajbeen229/SYS350/blob/main/pyVmomi/vmutils.py#L5)

The first thing we can do with pyVmomi is get information about our server. We can do this by simply printing `content.about` to the screen as shown below:

![image](https://github.com/user-attachments/assets/5cecab96-ff01-4962-af2c-70cfc9c6be18)

### [Session Information](https://github.com/ajbeen229/SYS350/blob/main/pyVmomi/vmutils.py#L13)

A second thing we can do with pyVmomi is getting our session information. This part is a little more complicated but it boils down to nested objects and where to find them. For instance, both the username and IP address of the session can be found at **`content.sessionManager.currentSession.<username / ipAddress>`**

![image](https://github.com/user-attachments/assets/6801001a-5436-490f-8529-576878f90688)
> For this part of the lab the hostname was pulled from a file.

### [VM Information](https://github.com/ajbeen229/SYS350/blob/main/pyVmomi/vmutils.py#L30)

The third thing we can do for now is listing out VM information. There are a few different ways to do this but to get to the VMs in pyVmomi we have to access:
```
for every child object in (each datacenter but in our case it's just one):
    
    content.rootFolder.childEntity

we'll do stuff to each VM in:
    
    vmFolder.childEntity
```

Then we can access a bunch of objects and methods through each VM themselves as seen in the reference.
> See reference link, search for 'VirtualMachine' in Managed Object Reference

For now, all of our information is under `VM.summary` is various locations as seen in [Lines 50-54](https://github.com/ajbeen229/SYS350/blob/main/pyVmomi/vmutils.py#L50) of `vmutils.py`.

And this is what it should look like when all parts are accessed correctly:

![image](https://github.com/user-attachments/assets/da24b712-e67d-4350-b90f-9a36f7168691)












