### Network Connectivity on Rocky

*Don't forget to configure firewalld settings*
```
firewall-cmd --permanent --add-service http
firewall-cmd --permanent --add-service https

OR

firewall-cmd --permanent --add-port 80/tcp
firewall-cmd --permanent --add-port 443/tcp

THEN

firewall-cmd --reload
``` 