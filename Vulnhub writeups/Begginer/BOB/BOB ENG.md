
# BOB - VulnHub Write-up

> **Platform:** VulnHub  
> **Difficulty:** Beginner  
> **Operating System:** Linux  

---

## 1. Machine Overview

### Description
The Milburg High school Server has just been attacked, the IT staff have taken down their windows server and are now setting up a Linux server running Debian. Could there a few weak points in the new unfinished server?

Your Goal is to get the flag in /
Hints: Remember to look for hidden info/files

---
## 2. Reconnaissance

The first stage of the assessment consisted of identifying the target machine in the local network and gathering information about its potential exposed services.
### 2.1 Host Discovery

To identify the target on the network, Netdiscover was used to perform ARP-based host discovery. 
This tool allows us to identify active devices within a local network by sending ARP requests and collecting their responses. It also provides useful information such as IP and MAC addresses.

**Command:**

```
netdiscover -r 192.168.1.0/24
```

**Findings:**

![[Pasted image 20261220133450.png]]

After analyzing the results, the target was identified with the following IP and MAC address:

- 192.168.1.25
- 08:00:27:03:42:2b
### 2.2 Port Scanning

Nmap was used to perform a comprehensive scan of the target, aiming to identify open ports, running services, their versions and potential security issues.

**Command:**

```
nmap -p- -sS -sC -sV --min-rate=5000 -n -Pn 192.168.1.25 -oN bob_scan.txt
```

**Command breakdown**

|    Parameter    | Description                                                                                                                                                           |
| :-------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|       -p-       | Scans all TCP ports, rather than only the most common ports                                                                                                           |
|       -sS       | Performs a TCP SYN scan, also known as a half-open scan. It sends SYN packets and analyzes the responses without completing the full TCP handshake in the usual case. |
|       -sC       | Executes Nmap's default set of NSE scripts to gather additional information about the detected services.                                                              |
|       -sV       | Attempts to identify the versions of the services running on the open ports.                                                                                          |
| --min-rate=5000 | Attempts to maintain a minimum packet sending rate of 5,000 packets per second.                                                                                       |
|       -n        | Disables DNS resolution, avoiding delays caused by reverse DNS lookups.                                                                                               |
|       -Pn       | Skips host discovery and treats the target as online, even if it does not respond to the usual host discovery probes.                                                 |

**Results:**
![[Pasted image 20261220134414.png]]


---
