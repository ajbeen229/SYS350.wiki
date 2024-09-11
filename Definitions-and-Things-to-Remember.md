## Provisions
| Thin Provisioning | Thick Provisioning |
| --- | ---|
| Files will only take the space they need | The entire disk is always allocated without room for shrinkage |

## Sysprep
'Sysprep' means to setup the VM in a clean way in order to have a nice template for later cloning. 

Script examples include:
> Install SSH
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```
> Adding a deployer user
```
New-LocalUser -Name deployer -Password <password variable> -AccountNeverExpires:$true
```
These are just a few examples of what might be included in a sysprep script. But really, include anything you want to make your life easier!









