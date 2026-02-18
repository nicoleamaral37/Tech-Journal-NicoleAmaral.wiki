## Grabbing Password Hashes
````
# Contains important user info, readable by all users
tail -n 3 /etc/passwd
# Where passwords are stored, only accessible by root
tail -n 3 /etc/shadow
````
<img width="660" height="376" alt="image" src="https://github.com/user-attachments/assets/a40e1d8c-608b-4c1e-b2f8-42ce11f3e9ba" />

## Unshadow
````
sudo unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt   
````

## Cracking with John
You need to unshadow 
````
sudo john --wordlist=rockyou.txt unshadowed.txt
````

## Format of Shadow File
<img width="1000" height="544" alt="image" src="https://github.com/user-attachments/assets/3c62f04d-dee9-4a21-999c-0b9c5d3764aa" />


## Cracking with Hashcat
````
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt rockyou.txt 
````

````
python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('Greteling',rounds=1000,salt='poPWvLT/CfA/sxS'))"
````
