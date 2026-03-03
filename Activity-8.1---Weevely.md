## Getting Weevely to work
````
pip install telnetlib3 --break-system-packages
nano /usr/share/weevely/modules/backdoor/tcp.py
````
Replace import telnetlib with import telnetlib3 as telnetlib