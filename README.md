# Lab 4: Active Reconnaissance and Vulnerability Assessment

- **Name:** ANNIS NAZIRA BINTI ZAINAN
- **Student ID:** 52215125325
- **Class:** L01-B01

---

## 1. Overview

This experiment aims to test active reconnaissance and web vulnerability assessment using an intentionally vulnerable web application. OWASP Juice Shop is used as the target, while Kali Linux acts as the attacking machine.

The main objective is to identify potential security flaws, assess vulnerabilities and document the results of the security assessment.

## 2. Target Setup (Victim)

The chosen target for this lab is OWASP Juice Shop, an intentionally vulnerable web application designed for security training and testing purposes. The application runs on localhost using Docker containers.

| Target Information | Details |
| --- | --- |
| Target Name | OWASP Juice Shop |
| Target Type | Vulnerable Web Application |
| Target IP Address | 127.0.0.1 |
| Port | 3000 |
| Protocol | HTTP |
| Target URL | http://127.0.0.1:3000 |
| Hosting Environment | Docker |

<img width="912" height="540" alt="image" src="https://github.com/user-attachments/assets/de61a07b-7d36-4cdd-8d1e-803fe24bf385" />

*Figure 1: OWASP Juice Shop Target Application*

## 3. Own Hosts (Attacker)

Kali Linux is used as the attacking machine in this experiment. It is installed in Oracle VirtualBox and provides several security testing tools for active reconnaissance and vulnerability assessment.

### Commands Used

```bash
whoami
hostname
ip addr
cat /etc/os-release
```

<img width="776" height="612" alt="image" src="https://github.com/user-attachments/assets/afe8a4b5-61a0-466b-889f-7fb535cc7a6f" />

*Figure 2: Attacker Machine Information*

![Operating System](images/os.png)

*Figure 3: Kali Linux Operating System Information*

## 4. Methodologies Used

- Nmap Scanning
- WhatWeb Scanning
- Nikto Scanning
- HTTP Header Analysis
- OWASP ZAP Scanning

## 5. Step-by-Step Walkthrough

### 5.1 Nmap Scanning

**Purpose:**

To determine open ports and active services on the target application.

**Command Used:**

```bash
nmap -sV -p 3000 127.0.0.1
```

<img width="1255" height="707" alt="image" src="https://github.com/user-attachments/assets/f973183f-aab4-4335-9a32-b87067981d98" />


*Figure 4: Nmap Scanning Result*

**Interpretation / Analysis:**

The open port indicates that the web application can be accessed through port 3000.

**Limitations:**

Nmap can detect open ports and services, but it does not identify application-level vulnerabilities.

---

### 5.2 WhatWeb Scanning

**Purpose:**

To identify the web technologies and applications used by the target website.

**Command Used:**

```bash
whatweb http://127.0.0.1:3000
```

<img width="1262" height="105" alt="image" src="https://github.com/user-attachments/assets/b7c2ec50-79b9-4f21-8541-4d11f12ee051" />

*Figure 5: WhatWeb Scanning Result*

**Interpretation / Analysis:**

The discovered technologies provide information about the technical environment of the target application.

**Limitations:**

WhatWeb may fail to detect all technologies used by the application.

---

### 5.3 Nikto Scanning

**Purpose:**

To identify potential vulnerabilities and security misconfigurations in the web server.

**Command Used:**

```bash
nikto -h http://127.0.0.1:3000
```

<img width="1362" height="627" alt="image" src="https://github.com/user-attachments/assets/f9559263-978d-4d03-ae4b-75f8ab1ac7ab" />

*Figure 6: Nikto Scanning Result*

**Interpretation / Analysis:**

The absence of certain security headers indicates potential weaknesses in the server's security configuration. These weaknesses may expose the application to web-based attacks.

**Limitations:**

Nikto may generate false-positive results that require manual verification.

---

### 5.4 HTTP Header Analysis

**Purpose:**

To analyse HTTP response headers and identify potential security configuration issues.

**Command Used:**

```bash
curl -I http://127.0.0.1:3000
```

<img width="647" height="476" alt="image" src="https://github.com/user-attachments/assets/1e48a310-7d31-4faa-b16f-e0009d8d69b0" />


*Figure 7: HTTP Header Analysis Result*

**Interpretation / Analysis:**

HTTP headers provide information about the security settings of the application. Missing security headers may reduce protection against browser-based threats.

**Limitations:**

Web application vulnerabilities cannot be fully identified through HTTP header analysis alone.

---

### 5.5 OWASP ZAP Scanning

**Purpose:**

To perform automated web application vulnerability scanning using OWASP ZAP.

**Steps:**

1. Open OWASP ZAP.
2. Select Automated Scan.
3. Enter the target URL: http://127.0.0.1:3000
4. Start the automated scan.

<img width="1180" height="465" alt="image" src="https://github.com/user-attachments/assets/ab2e445d-2ce3-4441-a211-dbe373469338" />


*Figure 8: OWASP ZAP Automated Scan*

**Interpretation / Analysis:**

OWASP ZAP is used to identify potential security vulnerabilities in the web application. However, the screenshot shows the automated scan in progress, so the final vulnerability alerts have not been confirmed.

**Limitations:**

Automated vulnerability scanning may fail to identify certain vulnerabilities. The results require manual validation to ensure accuracy.

---

## 6. Summary of Findings

| Tool | Purpose | Findings |
| --- | --- | --- |
| Nmap | Port and service detection | Port 3000 is open |
| WhatWeb | Web technology identification | Web technologies identified |
| Nikto | Web server vulnerability scanning | Potential missing security headers |
| curl | HTTP header analysis | HTTP response headers identified |
| OWASP ZAP | Web vulnerability scanning | Automated scan initiated; final results pending |

## 7. Conclusion

This lab demonstrates the use of active reconnaissance and vulnerability assessment techniques against OWASP Juice Shop. Nmap, WhatWeb, Nikto and HTTP header analysis provide useful information about the target application and its potential security weaknesses.

OWASP ZAP was also used to initiate an automated vulnerability scan. Further manual verification and completed scan results are necessary to confirm potential vulnerabilities.

All security testing was conducted in a controlled local laboratory environment for educational purposes.
