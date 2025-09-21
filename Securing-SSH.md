## How to prevent root SSH
sudo vi /etc/ssh/sshd_config

#PermitRootLogin prohibit-password

PermitRootLogin no

sudo systemctl restart sshd

sudo systemctl status sshd

## Difference Between
/var/log/btmp - Logs failed logins, local and SSH

journalctl -u sshd - contains all SSHD logs