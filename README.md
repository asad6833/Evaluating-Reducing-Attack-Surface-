# 🛡️ Evaluating & Reducing Attack Surface (Email Security Hardening Lab)

## 📌 Overview
This lab focuses on **Attack Surface Management (ASM)** by identifying, analyzing, and reducing vulnerabilities within an enterprise email system. The objective was to assess insecure mail protocols, implement secure configurations, and validate encrypted communications using industry-standard tools.

---

## 🎯 Objectives
- Identify insecure email protocols using network scanning
- Analyze attack surface exposure on a mail server
- Harden email services using secure configurations
- Implement TLS-based encryption using certificates
- Validate secure communication across mail protocols
- Capture and analyze encrypted traffic

---

## 🧠 Lab Scenario
Structureality engaged a security assessment to evaluate the attack surface of their mail server:

- **Target:** `mail.structureality.com (10.1.16.2)`
- Concern: Use of **insecure email protocols** and lack of encryption
- Requirement: Ensure only **secure, properly configured protocols** are allowed

As a security engineer, I was responsible for:
- Identifying vulnerabilities
- Implementing mitigation controls
- Verifying reduction of attack surface

---

## 🛠️ Tools & Technologies
- Kali Linux
- Nmap (Port Scanning)
- OpenSSL (TLS Testing)
- hMailServer (Mail Server)
- Windows Firewall
- Active Directory Certificate Services (AD CS)
- Win64 OpenSSL
- Wireshark (Packet Analysis)
- WinSCP

---

## ⚙️ Key Tasks Performed

### 1️⃣ Attack Surface Discovery (Pre-Scan)
- Used OpenSSL to test SMTP security → **Failed (No TLS support)**
- Conducted Nmap scan on mail server:

```bash
nmap MS10 -p 25,110,143,465,587,993,995 -o prescan.txt
Findings:

Open ports included insecure protocols (25, 110, 143)

Secure ports not properly configured

No certificate-based encryption

2️⃣ Mail Server Hardening

Disabled outdated TLS versions:

❌ TLS 1.0

❌ TLS 1.1

✅ TLS 1.2

✅ TLS 1.3

Configured secure ports:

SMTP (587) → STARTTLS (Required)

IMAP (993) → SSL/TLS

POP3 (995) → SSL/TLS

3️⃣ Firewall Attack Surface Reduction

Modified Windows Firewall rules:

❌ Removed insecure port 143

✅ Allowed secure port 995

✅ Reduced exposed attack surface by limiting insecure services

4️⃣ Post-Scan Validation
nmap MS10 -p 25,110,143,465,587,993,995 -o postscan.txt
Results:

Insecure ports → Filtered

Secure ports → Open

Attack surface significantly reduced

5️⃣ Certificate Implementation (PKI Integration)

Requested X.509 certificate via Active Directory

Exported certificate with private key (.pfx)

Extracted components using OpenSSL:

openssl pkcs12 -in mail.structureality.com.pfx -nocerts -out mail.pem
openssl rsa -in mail.pem -out mail.key
openssl pkcs12 -in mail.structureality.com.pfx -clcerts -nokeys -out mail.cer

Installed certificate in hMailServer

Applied certificate to:

Port 25 (SMTP)

Port 587 (SMTP)

Port 993 (IMAP)

Port 995 (POP3)

6️⃣ Secure Communication Validation
openssl s_client -starttls smtp -connect mail.structureality.com:25
Verified:

TLSv1.3 encryption

Certificate exchange

Secure cipher negotiation

7️⃣ Protocol Testing & Evidence Collection

Generated output files:

POP3.txt (Port 995)

IMAP.txt (Port 993)

eSMTP.txt (Port 587)

8️⃣ Secure Email Transmission Validation

Sent encrypted email using curl:

curl --ssl-reqd smtp://mail.structureality.com \
--mail-from Administrator@structureality.com \
--mail-rcpt Jaime@structureality.com \
--upload-file ~/POP3.txt \
--user 'Administrator@structureality.com:Pa55w0rd!'
9️⃣ Packet Capture & Traffic Analysis

Captured traffic using Wireshark

Applied filters for SMTP traffic

Verified:

TLSv1.3 handshake

Encrypted payload transmission

Secure session establishment

Saved captures:

Capture.pcapng

Email_Capture.pcapng

🔐 Key Security Concepts Demonstrated

Attack Surface Management (ASM)

Secure protocol enforcement

TLS/SSL encryption implementation

Public Key Infrastructure (PKI)

Network segmentation & firewall hardening

Secure service configuration

Traffic analysis & validation

Defense-in-depth strategy

📸 Evidence / Screenshots

Add screenshots in /screenshots folder

Nmap pre-scan results

hMailServer TLS configuration

Firewall rule updates

Certificate creation & export

OpenSSL validation output

Wireshark encrypted traffic capture

✅ Outcome

Eliminated insecure email protocols

Enforced encrypted communication across all mail services

Successfully implemented certificate-based authentication

Reduced attack surface exposure

Verified secure email transmission using packet analysis

📚 Lessons Learned

Misconfigured services significantly increase attack surface

TLS enforcement is critical for protecting email communications

Certificates must be properly generated and applied

Firewall rules play a major role in reducing exposure

Validation (Nmap + Wireshark) is essential after changes

💼 Career Relevance

This lab demonstrates skills relevant to:

Cybersecurity Engineer

Security Analyst (SOC)

Network Security Engineer

Cloud Security Engineer

🧩 Real-World Application

This lab reflects real-world enterprise security practices where:

Legacy protocols must be disabled

Encryption is mandatory for sensitive communications

Attack surface must be continuously monitored and reduced

Security validation is required after configuration changes

🚀 Skills Demonstrated

Network scanning & enumeration (Nmap)

TLS/SSL configuration and validation

PKI and certificate management

Firewall configuration and hardening

Secure email infrastructure setup

Packet analysis using Wireshark
