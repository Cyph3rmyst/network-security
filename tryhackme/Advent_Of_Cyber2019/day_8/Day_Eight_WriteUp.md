## OPERATION


The first objective was to enumurate for open ports in the target system

#### ENUMERATION

Nmap scan results:

![nmap](nmap_recon.png)

From the challenge we were provided with the login credentials:

Deploy and SSH into the machine:

```sh

Username: holly
Password: tuD@4vt0G*TU

```
![access](access.png)


I run "whoami" on the system i found who i am as the current user, i tried to see wat commands i could be allowed to run as root and found out i couldnt run  commands as root.

![sudo](sud-perms.png)


#### PRIVILEGE ESCALATION 


Having this ,the only way to get system level access was by elevating  privileges to root  by finding suid binaries of the system:

![suid binaries](suidbianries.png)


The binaries contained one binary which was:

```sh

/usr/bin/system-control

```

Researching on this binary i found out that it could allow one to run root level commands on the system no matter the user level  permissions.

#### ROOT FLAG

Manipulating the binary to list the contents of root directory and got the root flag:

![root](rootflag.png)


Having the root flag  it would be easier to get the user flag too.

The objective for user flag was to read the file in igor's directory ,but since i was logged in as holly i couldn't read the file so i used the binary to read the user flag


#### USER FLAG

![user](userflag.png).


Having done this all the objectives were accomplished.


