# Task 1 : Scan Your Local Network for open Ports
#### Objective : : Learn to discover open ports on devices in your local network to understand network exposure
## Tools : Nmap

## Table of content
1. Nmap Installation
2. Verify Installation
3. Find your local IP range
4. Perform a TCP SYN scan 
5. Some other commands
6. Capture Packet with wireshark
7. Research Common Services Running on Those PortsIdentify
8. Potential Security Risks from Open Ports
9. Save Nmap Scan Results as a File


## 1.Nmap Installation
### For Windows:
   - Go to https://nmap.org/download.html
   - Download the Windows installer.
   - Run the installer and follow the prompts.
   - Make sure to check "Add Nmap to PATH" during installation.
   

#### Here's a Complete visual guide for installation.

![Nmap Official Website](/download/home.png)
![Nmap Official Website](/download/win_other_os.png)
>Download the latest stable version.

![Nmap Official Website](/download/win_stable_version.png)

>Open he downloaded file and complete the setup.

![Nmap Official Website](/installation/windows/1.png)
![Nmap Official Website](/installation/windows/2.png)
![Nmap Official Website](/installation/windows/3.png)
![Nmap Official Website](/installation/windows/4.png)
![Nmap Official Website](/installation/windows/5.png)
![Nmap Official Website](/installation/windows/6.png)
![Nmap Official Website](/installation/windows/7.png)
![Nmap Official Website](/installation/windows/8.png)
![Nmap Official Website](/installation/windows/9.png)
![Nmap Official Website](/installation/windows/10.png)

---


### 2. Verify Installation  

 - Open Command Prompt.
   - Type: nmap --version
   - You should see the Nmap version installed. Similar to the Output below.
   ![Nmap Official Website](/nmap_version.png)

---

### 3. Find Your Local IP Range

 - Open Command Prompt.
   - Type: IPconfig
     Look for "IPv4 Address" and "Subnet Mask". Common private networks: 192.168.x.x, 10.x.x.x, 172.16.x.x.
     
     ![ipconfig](/ipconfig.png)

     - Quick method to infer /24 subnet:
     If your IP is 192.168.1.x and subnet mask 255.255.255.0, use 192.168.1.0/24.

### 4. Perform a TCP SYN scan
- Open Command Prompt.
   - Type:   nmap -sS 192.168.1.0/24
   - description: Performs a **TCP SYN (half-open) scan** against every host in the IPv4 subnet `192.168.1.0/24` (i.e., `192.168.1.1`–`192.168.1.254`). It discovers which hosts are up and which TCP ports appear open (or filtered) using SYN packets — faster and stealthier than a full TCP connect.

   You should see something like this.
   ![nmap_sS](/sS.png)
    
    ### Nmap Scan Analysis — `192.168.18.0/24` Results

#### Summary (hosts found)
- **192.168.18.1** — Host up. Ports: `23/tcp open (telnet)`, `53/tcp open (DNS)`, `80/tcp open (HTTP)`, `22/tcp filtered (ssh)`, `8022/tcp filtered (oa-system)`. MAC: **Huawei Technologies**.
- **192.168.18.15** — Host up. All scanned TCP ports closed (no open ports). MAC unknown.
- **192.168.18.21** — Host up. All scanned TCP ports closed. MAC unknown.
- **192.168.18.138** — Host up. `8100/tcp open (xprint-server)` — likely a network printer or print service. MAC unknown.
- **192.168.18.154** — Host up. All scanned TCP ports closed. MAC unknown.
- **192.168.18.54** — Host up. `135/tcp open (msrpc)`, `139/tcp open (netbios-ssn)`, `445/tcp open (microsoft-ds)`, `5357/tcp open (wsdapi)` — Windows/MS services (SMB/WSD). MAC unknown.

---

#### Detailed host-by-host breakdown & what it likely means

#### a) `192.168.18.1`  (Huawei)
- **Open:** `23/tcp (telnet)` — *Telnet is unencrypted; anyone on the network can intercept credentials.*  
- **Open:** `53/tcp (DNS)` — DNS service; if this is a router, it might be an internal resolver. Exposed DNS can be abused for amplification if UDP is open (report shows TCP).  
- **Open:** `80/tcp (HTTP)` — Web admin UI or local web service. Could be router/web device UI.  
- **Filtered:** `22/tcp (ssh)`, `8022/tcp (oa-system)` — firewall or host dropping/limiting probes. Filtered means packets were blocked/ignored.  
- **Actionable notes:** This IP is probably the gateway/router (Huawei MAC). Telnet on routers is risky. If telnet is enabled, disable or restrict it; use SSH with strong keys if remote admin needed.

#### b) Additional Hosts (`192.168.18.15, .21, .138, .154`)


| IP Address     | Status | Open Ports               | Likely Device Type     | MAC Address       | Action                           |
| -------------- | ------ | ------------------------ | ---------------------- | ----------------- | -------------------------------- |
| 192.168.18.15  | Up     | None (Closed)            | Workstation / Client   | 0E:4F:7D:52:91:E6 | Safe, no exposure                |
| 192.168.18.21  | Up     | None (Closed)            | Workstation / Client   | 7A:38:75:E1:0D:29 | Safe, no exposure                |
| 192.168.18.138 | Up     | 8100/tcp (xprint-server) | Printer / Print Server | 42:2D:E6:B5:C8:F7 | Check firmware & restrict access |
| 192.168.18.154 | Up     | None (Closed)            | Workstation / Client   | 7A:2C:14:25:8A:7F | Safe, no exposure                |


---
### 5. Some other commands
   - To scan a single IP:
     nmap 192.168.1.1

   - To scan a range of IPs:
     nmap 192.168.1.1-20

   - To scan an entire subnet:
     nmap 192.168.1.0/24

---
### 6. Packet Capture with wire shark
- Open Wireshark as Administrator

  - Start capture on your Wi-Fi or Ethernet interface
    (look for one with a live packet counter)

- In Command Prompt (Admin), run:

  - nmap -sS 192.168.18.54/24


- While the scan runs, Wireshark should show:


  - Source IP = your machine
  - Destination IPs = devices on your network
  
  - Protocol = TCP
  
  - Flags = SYN, SYN-ACK, RST
  
  - Ports = 22, 80, 443, etc.
  
  - Stop capture and apply this filter:
  
  - ip.src == your local IP

![wireshark](/wireshark.png)


---

###  7. Research Common Services Running on Those Ports

| **Port**     | **State** | **Service Name**                      | **Typical Use / Description**                                          |
| ------------ | --------- | ------------------------------------- | ---------------------------------------------------------------------- |
| **22/tcp**   | filtered  | **SSH (Secure Shell)**                | Used for secure remote login and file transfer (Linux/Unix systems).   |
| **23/tcp**   | open      | **Telnet**                            | Unencrypted remote terminal access (outdated and insecure).            |
| **53/tcp**   | open      | **DNS (Domain Name System)**          | Resolves domain names (like google.com → IP address).                  |
| **80/tcp**   | open      | **HTTP (Web Server)**                 | Used for web traffic (default port for websites).                      |
| **8022/tcp** | filtered  | **Alternate SSH / OA System**         | Sometimes used by devices (like routers or IoT) for remote management. |
| **135/tcp**  | open      | **MSRPC (Microsoft RPC)**             | Windows service for communication between apps and systems.            |
| **139/tcp**  | open      | **NetBIOS-SSN**                       | File and printer sharing (used in older Windows networking).           |
| **445/tcp**  | open      | **Microsoft-DS (SMB)**                | File and printer sharing (modern Windows systems).                     |
| **5357/tcp** | open      | **WSDAPI (Web Services for Devices)** | Used for network device discovery (printers, scanners).                |

---

### 8. Identify Potential Security Risks from Open Ports

| **Port**                          | **Risk Level** | **Potential Risks / Vulnerabilities**                                                             |
| --------------------------------- | -------------- | ------------------------------------------------------------------------------------------------- |
| **22 (SSH)**                      | 🟡 Medium      | Brute-force login attacks if weak passwords are used.                                             |
| **23 (Telnet)**                   |  High        | Sends credentials in plain text; easy to intercept — should be disabled.                          |
| **53 (DNS)**                      |  Medium      | May allow DNS amplification or cache poisoning attacks if misconfigured.                          |
| **80 (HTTP)**                     |  Medium      | If running outdated web server → could be exploited via web vulnerabilities (SQLi, XSS, etc.).    |
| **8022**                          |  Medium      | Custom port; may hide SSH or vendor management service — potential backdoor if unprotected.       |
| **135, 139, 445 (Windows ports)** |  High        | Common targets for ransomware (e.g., WannaCry), SMB exploits, or lateral movement within network. |
| **5357 (WSDAPI)**                 |  Medium      | Can leak information about network devices; should be limited to trusted networks.                |

---

### Recommendations

*  **Disable Telnet (23)** entirely.
*  **Restrict SMB (445, 139, 135)** to the local network only.
* **Enable a firewall** and use **strong authentication** on SSH.
*  **Keep your system and firmware updated** regularly.

---

### Save Nmap Scan Results as a File

- In Command Prompt (Admin), run:

  - nmap -sS 192.168.18.54/24 -oN scan_results.txt

  ![export](/export.png)

  - The scan_result.txt shoud be created on the same directory as the cmd is opened in.
