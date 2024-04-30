How to disable root ssh sessions form a linux system

Open up the sshd.config file using a text editor, then edit the permitrootlogin credential to be no and not yes.
save the file and it now should be disabled.

Locate a users id in linux:

id -u and the users name to locate the users id number