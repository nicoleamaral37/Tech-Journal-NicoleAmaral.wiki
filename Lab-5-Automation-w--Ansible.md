##  Install nslookup
````
sudo apt update
sudo apt install dnsutils
````

<img width="645" height="340" alt="image" src="https://github.com/user-attachments/assets/1119be41-8c8f-499d-82ed-673715250c98" />

Restart Ubuntu Connection
````
sudo nmcli con down ens18
sudo nmcli con up ens18
````