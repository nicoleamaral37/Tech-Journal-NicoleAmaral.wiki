sudo vi /etc/ssh/sshd_config

#PermitRootLogin prohibit-password

PermitRootLogin no

sudo systemctl restart sshd

sudo systemctl status sshd