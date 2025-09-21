How to create groups, add group members and adjust the rwx directory and file permission for user, groups and others.

useradd USERS 
passwd USER
groupadd GROUPNAME
usermod -aG GROUPNAME USER  // aG is append group
mkrdir /MYDIR
su - USER

chgrp GROUPNAME /MYDIR
chmod g+w /MYDIR/ //to add write privs to my marketing group dir



chmod -v 600 FILE