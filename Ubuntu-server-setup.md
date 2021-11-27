
# prerequisites 

First we have to create our user and secure our ssh.(You can skip this part if you are on a local machine)

In terminal type: 

`ssh root@your-server-ip`

`apt update`

`apt upgrade -y`

`adduser your-user-name`

`usermod -aG sudo your-user-name`

`ufw allow OpenSSH`

`ufw enable`

`ufw status`    ### to check

Open a new tab in your terminal with out closing the other one and type: 

`ssh-keygen -t rsa -b 4096`

add your secure passphrase and then type

`ssh-copy-id your-user-name@your-server-ip`

you can close this tab now.

Type 

`sudo nano /etc/ssh/sshd_config`

and change/create these settings:
```
PermitRootLogin no

PasswordAuthentication no

PermitEmptyPasswords no
```
Press CTRL+X, then Y and ENTER to save the file.

`sudo systemctl restart ssh`


