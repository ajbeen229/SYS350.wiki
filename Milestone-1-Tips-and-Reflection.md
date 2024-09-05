For this first milestone, the initial setup was fairly straightforward. You connect to the IPMI interface, configure the network and credentials, then you get a fancy GUI to mess around with in ESXi.

One part I didn't know about until a classmate told me was during the virtual switch setup. During this setup, there is a default option to add an uplink which is **NOT** recommended for now because it would require another physical NIC to connect to which we don't have. Now I know.

Furthermore, there is an important difference between thick and think disk provisioning. Thick provisioning basically means the VM will take up the entire space it's allocated on the disk. If it's 100GB, the VM will physically be 100GB. **Thin provisioning**, on the other hand, tells the VM to only take the space it needs. So, if allocated 100GB, maybe the VM only takes up 15GB and leaves room for other machines to use the disk space. This is usually **recommended** unless there is a beefy machine that will be on disk because there's no need to take up more space than necessary.

Lastly, this milestone was a great introduction to virtualization. This was built nearly from scratch, other than setting up the IPMI interfaces on the physical switches themselves, and was a fantastic hands-on lab.

# 
_p.s. you can clone a github wiki instead of the entire repo to upload markdown files directly from git!_