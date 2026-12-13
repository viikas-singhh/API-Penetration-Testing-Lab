# API Penetration Testing Lab

## 📌 Project Overview
This project documents my hands-on API security testing and practical exploitation within a controlled home lab environment. 

The objective is to demonstrate my ability to identify, exploit, and document API vulnerabilities based on the OWASP API Security Top 10, using the methodologies learned in the APIsec University API Penetration Testing course.

## 🛠️ Lab Environment & Tools
- **Target Application:** OWASP crAPI (Locally hosted via Docker at `http://127.0.0.1:8888`)
- **Mail Server:** MailHog (Local SMTP for intercepting emails)
- **Interception Tools:** Burp Suite Professional, mitmproxy
- **Fuzzing & Exploitation:** Postman, WFuzz, JWT Toolkit, Arjun
- **OS:** Kali Linux

## 🎯 Vulnerabilities Exploited
During this lab, I successfully identified and exploited the following critical API vulnerabilities:

1. **Broken Object Level Authorization (BOLA)** - Accessed other users' order details.
2. **Broken Function Level Authorization (BFLA)** - Bypassed access controls to access an admin endpoint and delete a video.
3. **Improper Assets Management** - Discovered a legacy `/v2/` API endpoint and exploited it to brute-force an OTP for Account Takeover.
4. **Mass Assignment (Business Logic)** - Injected negative price values to create a product, resulting in unauthorized financial credit.
5. **Server-Side Request Forgery (SSRF)** - Manipulated URL parameters to perform In-Band SSRF against a webhook and internal localhost.
6. **NoSQL Injection** - Bypassed coupon validation using MongoDB query operators.

## 📂 Repository Structure
- 📄 **README.md** - Project overview and summary (You are here).
- 📁 **screenshots/** - Contains Proof of Concept (PoC) screenshots for all exploited vulnerabilities (Redacted for security).
- 📄 **Learning-Notes.md** - Detailed technical documentation, observations, impacts, and remediation steps for each vulnerability.

## ⚠️ Disclaimer
All security testing was performed within authorized, intentionally vulnerable training environments (local Docker instances) for educational and portfolio purposes only. No production systems were harmed. Passwords, active tokens, and PII have been redacted from all public documentation.
