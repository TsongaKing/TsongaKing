# Hi, I'm Phangasasa Muhlaba

**Cloud Security Engineer in training** | Azure | DevSecOps | Networking | Blue team

I've just finished the final year of a Network Systems Diploma at Boston City Campus, Johannesburg, and I'm a **Student Intern at Nokia South Africa**, specialising in Internet Protocol (IP) networking.

I'm working towards cloud security: designing and defending cloud environments using what I've learned from networking, access control and system hardening. My focus is defensive. My penetration testing training means I understand how the attacks I'm defending against actually work. I learn by building, and every project below is documented so you can follow what I did and why.

[LinkedIn](https://www.linkedin.com/in/phangasasa-muhlaba-6826012b4) · [TryHackMe: KingTsonga](https://tryhackme.com/p/KingTsonga) · Phangi38@outlook.com

---

## Experience

**Student Intern, Network Infrastructure (IP)** | Nokia South Africa | Oct 2026 to Mar 2027
- Structured internship programme covering IP, Optical and Fixed Networks, specialising in IP networking
- Preparing for the Nokia NRS1 (4A0-100) certification

**MWR CyberSec Virtual Internship** | 2026 | Certificate of Completion
- 16-week web application security programme, finished with a black-box web application penetration test capstone
- [Verified credential](https://interns.mwrcybersec.com?hmac=339EEF954806489BF1C91BF61DD4157C3D98B28C2D5E7B086EFC3EF1B0777FBA)

---

## Featured Projects

### Security Operations

**[SQL Injection Attack Chain and Traffic Detection Analysis](https://github.com/TsongaKing/dvwa-sqli-detection-analysis)**
Attacked a deliberately vulnerable DVWA container from a separate Kali VM, captured the traffic with tcpdump, then analysed the capture from the defender's side.
- Confirmed SQL injection with four techniques (boolean-based blind, error-based, time-based blind, UNION-based) and enumerated the database
- Wrote a tiered-severity detection specification from what the capture showed: request rate from one IP, the sqlmap User-Agent, SQL keyword payloads and time-based delays

`sqlmap` `tcpdump` `Kali Linux` `DVWA` `Detection engineering`

**[Honeypot Logger](https://github.com/TsongaKing/honeypot-logger)**
Multi-protocol honeypot (FTP, SSH, HTTP, MySQL) that detects SQL injection, path traversal, shell injection, brute force and scanners, with real-time Discord alerts.
`Python` `asyncio` `Docker` `GitHub Actions`

**[Cyber Report Generator](https://github.com/TsongaKing/cyber-report-generator)**
Turns raw nmap, nikto and dirb output into structured PDF penetration test and SOC (Security Operations Centre) incident reports, with automatic severity ratings and remediation guidance.
`Python` `fpdf2` `Click` `Rich` `GitHub Actions`

**[Password Auditor](https://github.com/TsongaKing/password-auditor)**
Password strength checker using zxcvbn, aligned with NIST SP 800-63B, plus a Have I Been Pwned breach check that uses k-anonymity, so the password never leaves your machine.
`Python` `zxcvbn` `HIBP API` `GitHub Actions`

**MWR CyberSec Write-ups**
Penetration testing write-ups from the MWR programme:
- [OWASP Juice Shop and DOM XSS](https://github.com/TsongaKing/MWR-Cybersecurity-Journey): SQL injection authentication bypass, JWT analysis, MD5 hash cracking, DOM and reflected XSS, broken access control
- [File upload to RCE (Remote Code Execution)](https://github.com/TsongaKing/MWR-CyberSec-Virtual-Internship-Week-9): filter bypasses, then privilege escalation from www-data to root through a SUID binary
- [Injection attacks](https://github.com/TsongaKing/MWR-Internship-Week10): path traversal, local file inclusion, NoSQL injection
- [CSRF (Cross-Site Request Forgery)](https://github.com/TsongaKing/MWR-CyberSec-Programme), [XSS and session hijacking](https://github.com/TsongaKing/XSS-Session-Hijacking-Lab), [password hash cracking](https://github.com/TsongaKing/Password-Hash-Cracking-Lab)

### Cloud and DevSecOps

**[AI-Powered Security Lab (MCP + Docker + Ubuntu)](https://github.com/TsongaKing/ai-kali-lab)**
Python MCP (Model Context Protocol) server that lets Claude AI run 7 security tools (nmap, nikto, dirb, sqlmap, hydra, whatweb, wafw00f) inside a Docker lab.
- 3 containers (Ubuntu 24.04 tool server, DVWA, MariaDB) orchestrated with Docker Compose
- Safety controls: target whitelisting, input validation, command injection protection, audit logging, dropped Linux capabilities, a Docker secret for the database root password, and a non-root user
- Apache hardening on the target: security headers, version concealment, HttpOnly cookies

`Docker` `Python` `FastAPI` `MCP` `Ubuntu 24.04` `MariaDB` `GitHub Actions`

**[Azure VM with NGINX](https://github.com/TsongaKing/DevOps-HNG-Stage-0---NGINX-Config)**
Deployed and configured NGINX on an Azure virtual machine to serve a web page over a public IP, documented step by step with the problems I hit along the way.
`Azure` `NGINX` `Linux`

**[FastAPI Book API with CI](https://github.com/TsongaKing/fastapi-book-project)**
REST API built from the HNG DevOps template, containerised with Docker Compose behind an NGINX reverse proxy. I fixed a startup crash, double-prefixed routes and a database that reset on every request, then wired up a GitHub Actions pipeline that runs the pytest suite on every push.
`Python` `FastAPI` `Docker` `NGINX` `pytest` `GitHub Actions`

**[Number Classification API](https://github.com/TsongaKing/Number-Classification-API)**
Java Spring Boot REST API deployed to Azure App Service (Web App) through an automated GitHub Actions build-and-deploy pipeline.
`Java` `Spring Boot` `Azure` `GitHub Actions`

### Networking

**[Segmented Enterprise Network with DMZ (Cisco Packet Tracer)](https://github.com/TsongaKing/dmz-enterprise-network-lab)**
Three-zone network (Outside, DMZ, Inside) behind a Cisco ASA firewall, with VLANs for Finance, IT and Guest, inter-VLAN routing on a Layer 3 switch, NAT/PAT and least-privilege ACLs (Guest cannot reach Finance or IT).
- Diagnosed a DMZ connectivity fault hop by hop (gateway, trunks, ACL hit counters, ARP, spanning tree) and traced it to a firewall interface that silently reverted to shutdown

`Cisco ASA` `Cisco IOS` `VLANs` `NAT/PAT` `ACLs`

---

## Technical Skills

| Area | Tools and concepts |
|---|---|
| Cloud | Microsoft Azure: VMs, Virtual Networks, NSGs (Network Security Groups), Microsoft Entra ID (formerly Azure AD), identity and access management, storage |
| DevOps | Git, GitHub Actions, Docker, Docker Compose, NGINX |
| Networking | TCP/IP, DNS, DHCP, routing and switching, VLANs, Cisco ASA, NAT/PAT, ACLs |
| Systems | Linux (Ubuntu, Kali), Windows Server, Hyper-V, VMware, VirtualBox |
| Languages | Python (FastAPI), Java (Spring Boot), Bash; MySQL, MariaDB |
| Security | OWASP Top 10, Burp Suite, nmap, sqlmap, Gobuster, Hydra, Hashcat, John the Ripper, tcpdump |
| AI | MCP server development, AI-assisted security tooling |

Diploma coursework (not held certifications): Azure Fundamentals, Azure Administrator, Security+, Linux+, Network+, A+, CCNA.

---

## 2027 Goals

- Pass the Nokia NRS1 (4A0-100) certification
- Earn my first cloud certification
- Build and document more Azure security projects, starting with infrastructure-as-code security scanning
- Land a cloud security role
