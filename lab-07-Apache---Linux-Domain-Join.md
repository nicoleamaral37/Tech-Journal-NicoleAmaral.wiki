## Linux Domain Join
_Install realmd_

Install realmd samba samba-common oddjob oddjob-mkhomedir sssd

realm join --user=nicole.amaral-adm@NICOLE.LOCAL NICOLE.LOCAL

realm list


## Apache Installation Instructions
 dnf install -y httpd

 sudo systemctl enable httpd && sudo systemctl start httpd

 cd /var/www/html \\is the default document root for our web server, all web assets will be held here

 vi index.html \\to make your first webpage

### Firewall-cmd config
To permanently open http and https on your firewall.


firewall-cmd --permanent --add-service=http && firewall-cmd --permanent --add-service=https

OR

firewall-cmd --permanent --add-port=80/tcp && firewall-cmd --permanent --add-port=443/tcp