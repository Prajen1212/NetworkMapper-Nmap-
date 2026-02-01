
# 🔹 Cybersecurity: Port Scanning & Open Ports Q&A

---

## 1. What is an open port?

An **open port** is a **network port** on a device that is **actively accepting connections or data**.

* Each port corresponds to a **service or application** (e.g., HTTP on port 80, SSH on port 22).
* Open ports allow communication but can also be **entry points for attackers** if unprotected.

**Example:**

* A web server listens on port 80 → requests from browsers reach the server through this port.

**Key Takeaway:**

> An open port is a communication channel ready to receive data — necessary for services, but potentially risky.

---

## 2. How does Nmap perform a TCP SYN scan?

**TCP SYN scan** (`-sS`) is a **half-open scan** that checks for open ports without completing the full TCP handshake.

**Steps:**

1. Nmap sends a **SYN packet** to the target port.
2. Target responds:

   * **SYN/ACK → Open** (Nmap sends RST to avoid full connection)
   * **RST → Closed**
   * **No response / ICMP unreachable → Filtered**

**Why “stealthy”?**

* The scan does not complete the handshake, leaving minimal evidence in logs.

**Example Command:**

```bash
sudo nmap -sS -p 22,80,443 192.168.18.0/24
```

---

## 3. What risks are associated with open ports?

Open ports can expose a system to attacks:

| **Risk**                        | **Description**                                                          |
| ------------------------------- | ------------------------------------------------------------------------ |
| Unauthorized Access             | Attackers exploit weak passwords to gain access (e.g., SSH brute-force). |
| Exploitation of Vulnerabilities | Outdated services (e.g., SMB) can be attacked by malware/ransomware.     |
| Information Leakage             | Some ports reveal system/network info (e.g., WSDAPI 5357).               |
| Malware / Remote Control        | Open ports can be used as backdoors.                                     |
| Network Reconnaissance          | Attackers map active services for targeted attacks.                      |
| Denial of Service (DoS)         | Open ports may be flooded, disrupting services.                          |

**Key Tip:** Minimize open ports to only those necessary and protect them properly.

---

## 4. Explain the difference between TCP and UDP scanning

| Aspect      | **TCP Scan**                                 | **UDP Scan**                                              |
| ----------- | -------------------------------------------- | --------------------------------------------------------- |
| Protocol    | Connection-oriented                          | Connectionless                                            |
| Detection   | Uses handshake to identify open/closed ports | Checks responses (or no response) to determine port state |
| Reliability | High                                         | Lower; may miss open ports                                |
| Speed       | Faster                                       | Slower; may require retries                               |
| Use Cases   | SSH, HTTP, SMB                               | DNS, NTP, SNMP                                            |

**Summary:** TCP scanning is reliable, UDP scanning is trickier but necessary to discover all services.

---

## 5. How can open ports be secured?

**Best practices to secure open ports:**

1. **Close unnecessary ports** – disable unused services (e.g., Telnet 23).
2. **Use firewalls** – allow only trusted IPs.
3. **Enable strong authentication** – passwords, SSH keys.
4. **Encrypt traffic** – use HTTPS, SFTP instead of HTTP/FTP.
5. **Keep software updated** – patch vulnerabilities regularly.
6. **Port forwarding & NAT** – expose only essential ports.
7. **Use IDS/IPS** – monitor traffic for suspicious activity.
8. **Regular scanning** – ensure only required ports remain open.

---

## 6. What is a firewall’s role regarding ports?

A **firewall** controls **traffic to and from ports**, acting as a **gatekeeper**:

* **Access Control:** Allow or block specific ports or IPs.
* **Traffic Filtering:** Inspect packets by port, protocol, or application.
* **Reduce Attack Surface:** Block unnecessary ports to minimize entry points.
* **Logging & Monitoring:** Track connection attempts and suspicious activity.
* **Port Forwarding / NAT:** Expose only selected ports externally.

**Types of Firewalls:**

* Host-based (Windows Firewall, UFW)
* Network-based (Cisco ASA, pfSense)
* Next-generation (NGFW) – adds application-level inspection

---

## 7. What is a port scan and why do attackers perform it?

**Port scan:** Probing a system to identify which ports are **open, closed, or filtered**.

**Why attackers perform it:**

* Identify active services
* Find vulnerabilities in outdated or misconfigured services
* Map network topology
* Plan targeted attacks

**Legitimate uses:**

* Network administration
* Security auditing / penetration testing
* Monitoring service availability

**Key Takeaway:**

> Port scanning is like “checking which doors are unlocked” — useful for both defenders and attackers.

---

## 8. How does Wireshark complement port scanning?

Wireshark is a **packet analyzer** that provides **deep visibility** into network traffic:

1. **Capture scan traffic** – confirms responses from open/closed/filtered ports.
2. **Detect security issues** – identifies suspicious services or malicious traffic.
3. **Analyze protocols** – reveals how services communicate on open ports.
4. **Troubleshooting** – verify firewall rules and connectivity.

**Combined benefit:**

| Port Scan               | Wireshark                                      |
| ----------------------- | ---------------------------------------------- |
| Finds open/closed ports | Shows actual packet-level behavior             |
| Identifies services     | Reveals detailed protocol traffic              |
| Maps attack surface     | Helps in security analysis and troubleshooting |

**Summary:** Together, Nmap and Wireshark give **comprehensive network discovery and security insight**.

---
