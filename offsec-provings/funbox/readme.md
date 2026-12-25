# Funbox-rookie

**Platform:** Offensive-Security Proving Grounds
**Date:** Fri Dec 25 14:23:47 UTC 2026

## Recon and Enumeration

Scanning with nmap for open ports and the services running:

**command:**
```nmap -sV -sC {ip}```
![img](img1.png)

We find  open ports:
- 21 - File Transfer Protocol (ftp)
- 22 - Secure Shell (ssh)

## FTP enumeration
Ftp anonymous login is allowed,what can we find?

![img](img2.png)

And we have some zip files in the curent folder.
**Objective:**
Obtain those zip files and try to crack them and see what we can find.

![img](img7.png)


Obtaining the file we crack them with a python script [python]
 and obtain ```all_hashes.txt```.

We crack the hashes with ```john```:

**command:**
```john allhashes.txt```


## Findings

In tom.zip we get the password: **iubire** which unzips *tom.zip* and we get an ssh key:
**id_rsa** -- an RSA private key

## ssh login
We use the key obtained to login as tom:

**Command:**
``` ssh -i id_rsa tom@{ip} ```

![img](img3.png)

In the home folder we find a file named ```local.txt``` which is the first flag:

![img](img4.png)

## privilege escalation

To elevate our privileges we use the .mysql_history where we find tom's password:

![img](img8.png)

![img](img5.png)

The account has root access.

With that we now have full access to the system and can act on objectives.

## Actions on Objectives

Finding the root flag:

![img](img6.png)

