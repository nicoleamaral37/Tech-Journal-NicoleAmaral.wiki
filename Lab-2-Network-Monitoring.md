### Enabling SNMP in PfSense

On the PfSense web GUI: Services > SNMP

<img width="880" height="664" alt="image" src="https://github.com/user-attachments/assets/da3a3225-2fb2-43b6-b5f2-188885abc30f" />

Restart the server

<img width="1160" height="69" alt="image" src="https://github.com/user-attachments/assets/6f2f27b0-9795-42f8-b2e0-d240d6db6552" />

### Installing nslookup on Linux
sudo dnf install bind-utils -y

###T Troubleshooting

I forgot to add nicole.local to the search domain in nmtui. Then restart with 'sudo systemctl restart NetworkManager'
