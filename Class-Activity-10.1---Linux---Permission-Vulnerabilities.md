## Changing Perms

To make it world writable
````
sudo chmod o+w <Filename>
````

Set suid bit
````
sudo chmod u+s <filename>
````

Change file user/group ownership (root as ex)
````
sudo chown root:root <filename>
````



## how to search for all suid on system

````
find / -type f -perm /4000 -exec ls -l {} \; 2>/dev/null

````

## How to Search for world Writable Files

````
find / -type f -perm -o=w  -exec ls -l {} \; 2>/dev/null | grep "test.txt"

````

### Hunting down a more specific world writeable file

````
find / -type f -perm -o=w  -exec ls -l {} \; 2>/dev/null | grep -vE "sys|proc" | grep -E "\bs"

````