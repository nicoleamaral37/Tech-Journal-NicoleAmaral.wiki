## CEWL
**Stands for Custom Word List Generator. It spiders a given URL, using the specified depth, and returns a wordlist.**

Grab all words on the specified page that begin with a capital letter, then store them in a file
````
cewl -d 3 http://10.0.5.21/bios/bilbo | grep -E '^[A-Z]' > passwords.txt
````
## rsmangler
** Uses a small wordlist (we used max 5 words) to generate common password patterns, things like l33t speak, caps, and years. **

Take passwords, and mangle them with a minimum of 9 letters, max of 12.
````
cat passwords.txt | rsmangler -m 9 -x 12 --files - > mangled.txt
````

## Hydra
**Brute-forces a list of usernames/passwords on a target. a logon cracker.**

Supply a username and a list of passwords, '-t' references the number of threads (I maxed out 64 for ssh), and the protocol.
````
sudo hydra -l <username> -P passwords.txt -t 4 http-get://10.0.5.21/admin
````

## dirb
**Scan a target recursively, looks for hidden files, directories, and web objects**
````
sudo dirb http://10.0.5.21 -r
````

Output:

<img width="640" height="736" alt="image" src="https://github.com/user-attachments/assets/7009cc41-d55b-4c73-8b58-bb50f28354d0" />
