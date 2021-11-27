
# Prerequisites 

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

# Program installation and configuration
We're gonna need LAMP, Composer and Adminer

In terminal type:


`sudo apt install adminer apache2 mysql-server libapache2-mod-php git unzip php php-{apcu,cli,fpm,json,common,mysql,zip,gd,intl,mbstring,curl,xml,pear,tidy,soap,bcmath,xmlrpc}`

## Apache
In terminal type:
`sudo ufw allow in "Apache"`

Traffic on port 80 is now allowed through the firewall. 

Test in browser with

http://your-server-ip

You’ll see the default Ubuntu 20.04 Apache web page.

**Notice:**
For now this is enough but in a production server with a TLS/SSL certificate you should change it to:

`sudo ufw allow in "Apache Secure"`

**Enable PHP FPM**
In terminal type:

`sudo a2enmod proxy_fcgi setenvif`

`sudo a2enconf php7.4-fpm`

`sudo systemctl restart apache2`

