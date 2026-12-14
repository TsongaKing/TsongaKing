# Hi, I'm Phangasasa Muhlaba

**Cloud Security Engineer in training** | Azure | DevSecOps | Networking | Blue team

I studied Network Systems at Boston City Campus, Johannesburg, majoring in cloud security and networking. I'm currently a **Student Intern at Nokia South Africa**, specialising in Internet Protocol (IP) networking.

I'm working towards cloud security: designing and defending cloud environments using what I've learned from networking, access control and system hardening. My focus is defensive, and my penetration testing training means I understand how the attacks I'm defending against actually work. I learn by building, and every project below is documented so you can follow what I did and why.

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

### Cloud and DevSecOps

**Azure Cloud Deployment with CI/CD**
Containerised FastAPI application deployed to an Azure virtual machine behind an NGINX reverse proxy, built and shipped through a GitHub Actions pipeline, with operational monitoring.
`Azure` `Docker` `GitHub Actions` `FastAPI` `NGINX` `Linux`

**Number Classification API**
Java Spring Boot microservice deployed to Azure Web App with an automated GitHub Actions pipeline.
`Java` `Spring Boot` `Azure` `GitHub Actions`

**AI-Powered Security Lab (MCP + Docker + Ubuntu)**
Python MCP (Model Context Protocol) server that lets Claude AI run 7 security tools (nmap, nikto, dirb, sqlmap, hydra, whatweb, wafw00f) inside an isolated Docker lab.
- 3 containers (Ubuntu 24.04 tool server, DVWA, MariaDB) orchestrated with Docker Compose on isolated networks
- Safety controls: target whitelisting, input validation, command injection protection, audit logging, dropped Linux capabilities, Docker secrets and a non-root user
- Apache hardening on the target: security headers, version concealment, HttpOnly cookies

`Docker` `Python` `FastAPI` `MCP` `Ubuntu 24.04` `MariaDB`

### Security Operations

**SQL Injection Attack Chain and Traffic Detection Analysis**
Attacked a deliberately vulnerable DVWA container from a separate Kali VM, captured the traffic with tcpdump, then analysed the capture from the defender's side.
- Confirmed SQL injection with four techniques and enumerated the database
- Wrote a tiered-severity detection specification from what the capture showed: request rate from one IP, the sqlmap User-Agent, SQL keyword payloads and time-based delays

`sqlmap` `tcpdump` `Kali Linux` `DVWA` `Detection engineering`

**Honeypot Logger**
Multi-protocol honeypot (FTP, SSH, HTTP, MySQL) that detects SQL injection, path traversal, shell injection, brute force and scanners, with real-time Discord alerts.
`Python` `asyncio` `Docker` `GitHub Actions`

**Cyber Report Generator**
Turns raw nmap, nikto and dirb output into structured PDF penetration test and SOC (Security Operations Centre) incident reports, with automatic severity ratings and remediation guidance.
`Python` `fpdf2` `Click` `Rich`

**Password Auditor**
Password strength checker using zxcvbn, aligned with NIST SP 800-63B, plus a Have I Been Pwned breach check that uses k-anonymity, so the password never leaves your machine.
`Python` `zxcvbn` `HIBP API`

**MWR CyberSec Write-ups**
Penetration testing write-ups from the MWR programme, including a full OWASP Juice Shop test: file upload to RCE, DOM and stored XSS, SQL injection authentication bypass, JWT analysis, broken access control, CSRF, and privilege escalation from www-data to root via a SUID binary.

### Networking

**Segmented Enterprise Network with DMZ (Cisco Packet Tracer)**
Three-zone network (Outside, DMZ, Inside) behind a Cisco ASA firewall, with VLANs for Finance, IT and Guest, inter-VLAN routing on a Layer 3 switch, NAT/PAT and least-privilege ACLs (Guest cannot reach Finance or IT).
- Diagnosed a DMZ connectivity fault hop by hop (gateway, trunks, ACL hit counters, ARP, spanning tree) and traced it to a firewall interface that silently reverted to shutdown

`Cisco ASA` `Cisco IOS` `VLANs` `NAT/PAT` `ACLs`

Each coded project has a GitHub Actions CI pipeline.

---

## Technical Skills

| Area | Tools and concepts |
|---|---|
| Cloud | Microsoft Azure: VMs, Virtual Networks, NSGs, Azure AD, identity and access management, storage |
| DevOps | Git, GitHub Actions, Docker, Docker Compose, NGINX |
| Networking | TCP/IP, DNS, DHCP, routing and switching, VLANs, Cisco ASA, NAT/PAT, ACLs |
| Systems | Linux (Ubuntu, Kali), Windows Server, Hyper-V, VMware, VirtualBox |
| Languages | Python (FastAPI), Java (Spring Boot), Bash; MySQL, MariaDB |
| Security | OWASP Top 10, Burp Suite, nmap, sqlmap, Gobuster, Hashcat, John the Ripper, tcpdump, tshark |
| AI | MCP server development, AI-assisted security tooling |

Diploma coursework (not held certifications): Azure Fundamentals, Azure Administrator, Security+, Linux+, Network+, A+, CCNA.

---

## 2027 Goals

- Pass the Nokia NRS1 (4A0-100) certification
- Earn my first cloud certification
- Build and document more Azure security projects, starting with infrastructure-as-code security scanning
- Land a cloud security role

---

## Connect

[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · [TryHackMe: KingTsonga](https://tryhackme.com/p/KingTsonga) · Phangi38@outlook.com
