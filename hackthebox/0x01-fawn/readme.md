# FAWN

- **Difficulty:** Very Easy
- **Date:** 06/12/2026
- **Platform:** Hack The Box

## 1. Port Scanning with Nmap

![alt text](case1.png)


```
sudo nmap -sV 10.129.49.61 -sC -Pn
```

**Flags:**

- `-sV` – Detect service versions.
- `-sC` – Run Nmap's default script set.
- `-Pn` – Skip host discovery and treat the target as online.

### Key Finding: Anonymous FTP Access

The Nmap scan reveals an important finding:

**`ftp-anon: Anonymous FTP login allowed (FTP code 230)`**

This indicates that the FTP service allows users to log in without a personal account.

Default login credentials:

- **Username:** `anonymous`
- **Password:** `anonymous`

## 2. Accessing the FTP Server

![alt text](case2.png)

After successfully logging in, we can use the `ls` command to list the available files and directories on the FTP server.



## 3. Retrieving the Flag

The flag is accessible through the FTP server.

![alt text](case3.png)


## 4. Lessons Learned

Although this was a simple discovery, allowing anonymous FTP access is a security misconfiguration that can introduce several risks:

- **Information Disclosure:** Unauthorized users may access sensitive files, such as backups, source code, and configuration files.
- **Data Exfiltration:** Exposed files can be downloaded and transferred outside the organization.
- **Malicious File Uploads:** If write permissions are enabled, attackers may upload malicious files.
- **Lateral Movement:** Exposed credentials or sensitive information may help attackers gain access to other systems within the network.

**Key Takeaway:** Anonymous FTP access should be carefully controlled. If public access is not required, disable it. If it is necessary, restrict permissions and limit access to non-sensitive files.

