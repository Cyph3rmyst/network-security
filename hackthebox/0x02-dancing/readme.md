# DANCING

- **Level:** Very Easy
- **Date:** 07/12/2026
- **Platform:** Hack The Box

## Walkthrough

### 1. Port Scanning

We start by scanning the target using Nmap.

![Nmap scan](case1.png)

**Finding:**
- Port `445/tcp` is open.
- Port 445 runs SMB (Server Message Block).
- SMB version 3.1.1 is supported.

This tells us that the target is running an SMB service and accepting network connections.

### 2. SMB Share Enumeration

Next, we use `smbclient` to discover the available SMB shares.

![Nmap scan](case2.png)

**Command:**

```bash
smbclient -L 10.129.46.85
```

**What it does:**
- `smbclient`: Connects to an SMB server.
- `-L`: Lists available shared resources.
- `10.129.46.85`: Target IP address.

**Finding:**

We discover four shares:
- ADMIN$
- C$
- IPC$
- WorkShares

`WorkShares` is particularly interesting because it may contain accessible user files.

### 3. Testing Anonymous Access

![Nmap scan](case3.png)

Next, we try listing the shares without providing a password.

**Command:**

```bash
smbclient -L 10.129.46.85 -N
```

**What it does:**
- `-N`: Does not prompt for a password.

**Finding:**

The server allows anonymous enumeration. However, this does not mean every share is accessible.

### 4. Accessing WorkShares

We attempt to connect to the discovered shares.

**Command:**

```bash
smbclient //10.129.46.85/WorkShares -N
```

**Finding:**

Access is granted without providing credentials.

We list the contents:

```bash
ls
```

Two directories are discovered:

- `Amy.J`
- `James.P`

### 5. Exploring User Directories

We navigate into the directories to inspect their contents.

```bash
cd James.P
ls
```

We discover a file containing the Hack The Box flag.

### 6. Capturing the Flag

We retrieve the discovered file and read its contents.

![Captured flag](case4.png)

## Key Findings

- SMB service running on TCP port 445.
- SMB 3.1.1 supported.
- Anonymous share enumeration permitted.
- `WorkShares` accessible without authentication.
- User directories exposed through the share.
- Flag successfully retrieved.

## Lessons Learned

SMB enumeration can reveal shared resources and **potentially expose sensitive files when access permissions are misconfigured.**
