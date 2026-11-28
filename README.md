<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0d1117,50:7a0f0f,100:ff2a2a&section=header&text=Amine%20Brihi&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=Cybersecurity%20Master%27s%20Student&descSize=18&descAlignY=60" alt="Amine Brihi banner" width="100%" />

**Offensive Security Enthusiast** · **Web & Active Directory Pentesting** · **CTF Player**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amine-brihi/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-C11111?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/nobody0x1)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=111927)](https://profile.hackthebox.com/profile/019d26b8-a814-710c-83ea-658c8b474f3d)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@nobody_0x1)
[![Gmail](https://img.shields.io/badge/contact.aminebrihi@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact.aminebrihi@gmail.com)

<a href="https://github.com/nobody-0x1">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3500&pause=1500&color=FF2A2A&center=true&vCenter=true&width=640&lines=Exploring+offensive+security+through+labs%2C+research+and+CTFs;Breaking+down+attack+techniques+to+understand+how+to+defend+them;Building+toward+a+career+in+penetration+testing+and+red+teaming" alt="Typing animation" />
</a>

</div>

<br>

## `> about me`

I'm Amine, a Master's student in Cybersecurity of Networks & Information Systems at Université Moulay Ismail in Meknes, Morocco. My path started with a technician diploma in digital infrastructure (ISTA Khémisset), continued with a professional bachelor's in cybersecurity (EST Casablanca), and now leads to my master's. Along the way I focused on web and Active Directory pentesting, did a web pentesting internship at Techso Group, and built my bachelor's PFE around attacking and monitoring an Active Directory environment.

I learn by doing: hands-on labs, CTF competitions, academic projects and technical documentation. I lead the CTF team **R3D HUNT3RS**, and we won 1st place at CYBERIA 2026 and reached the Top 20 in the MACC 2026 national final.

> [!IMPORTANT]
> I'm currently looking for a **PFE internship in offensive security (pentest / red teaming)**.

### Motivation

What pulls me into offensive security is the question of *how things break*. To secure a system properly, I think you first have to understand how an attacker would approach it, so I want to understand attack techniques and use that knowledge to assess and strengthen systems. CTFs and labs are where I practice that safely, and each new challenge shows me a gap in my methodology to fix. My goal is to grow into a skilled penetration tester and red team professional, and a PFE internship is the next step toward it.

---

## `> security focus`

| Offensive | Defensive & analysis |
|:--|:--|
| Web Application Security | Vulnerability Assessment |
| Active Directory Security | Security Auditing |
| Penetration Testing | Network Security |
| Red Teaming | Digital Forensics & Incident Response |

---

## `> skills`

*What I can do and the tools I use to do it. These are tools I use, study, or have practical exposure to.*

### Web application pentesting

| Skill | Tools |
|:--|:--|
| Recon & port scanning | `nmap` · Google dorking |
| Directory & content discovery | `ffuf` · `dirb` · `dirbuster` |
| Vulnerability scanning | `nikto` · `wpscan` · `Nessus` · `OpenVAS` · `OWASP ZAP` |
| Manual testing & proxying | `Burp Suite` |
| SQL injection exploitation | `sqlmap` |
| Methodology | OWASP, writing security recommendations |

### Active Directory pentesting

| Skill | Tools |
|:--|:--|
| Network & service discovery | `nmap` · `rustscan` |
| SMB / RPC / LDAP enumeration | `smbclient` · `smbmap` · `rpcclient` · `ldapsearch` · `NetExec` |
| Kerberos attacks & user enumeration | `kerbrute` · `impacket` tools |
| Attack path analysis & AD abuse | `BloodHound` · `bloodyAD` |
| Automated testing | `ADscan` |
| AD security auditing | `PingCastle` |

### Detection & monitoring

| Skill | Tools |
|:--|:--|
| SIEM deployment & attack detection | `Wazuh` |
| Security audits (Linux hardening) | `Lynis` · `PingCastle` |

### Systems, networking & automation

| Area | Stack |
|:--|:--|
| **Systems** | `Linux` · `Windows` · `Windows Server` |
| **Networking** | `Cisco Networking` · `Switching & Routing` · `TCP/IP` |
| **Virtualization** | `VMware` · `VirtualBox` · `Hyper-V` · `Proxmox` |
| **Containers & Cloud** | `Docker` · `OpenStack` · `Azure` |
| **Programming & Automation** | `Python` · `Bash` · `TypeScript` · `Git` · `GitHub` · `GitLab` |

---

## `> pfe`

### Active Directory Pentest & Attack Detection with Wazuh
*Bachelor's PFE · EST Casablanca · 2025 · academic project, no public repository*

An end-to-end look at Active Directory security, from the attacker's side and the defender's side.

- **Offensive side:** penetration testing activities against an Active Directory environment.
- **Automation:** tests automated with the internal platform **CisiSec**.
- **Audit:** AD security assessment with **PingCastle**.
- **Detection:** **Wazuh** deployed to monitor the environment and detect the attacks carried out.

`Active Directory` `Windows Server` `Wazuh` `PingCastle` `CisiSec`

---

## `> projects`

### [Access Control System Simulator: Attack & Defense](https://github.com/nobody-0x1/access-control-simulator)
[Repository](https://github.com/nobody-0x1/access-control-simulator) · [Demo video](https://youtu.be/BlO9LJMxUiU)

An interactive web simulator of a physical access control system, built to show how authentication mechanisms get attacked and how to defend them.

- **Authentication:** PIN, RFID badge, fingerprint, and multi-factor (PIN + badge).
- **Attack simulation panel:** brute force, badge cloning, terminal-based attacks, social engineering attempts.
- **Defenses:** maximum attempt limits, alarm with audio alerts, cloned badge detection.
- **Monitoring:** access logs with timestamps, security alerts, attack detection logs, statistics dashboard.
- **Interface:** interactive 4-floor building view, dark/light mode, responsive layout.

`Next.js` `React` `TypeScript` `Tailwind CSS`

### [IDEH CASA OSINT CTF: write-up](https://github.com/nobody-0x1/IDEH-CTF-V7-2026)
My write-up of the OSINT challenges from IDEH CTF 2026 (INPT).

---

## `> experience`

**Cybersecurity Intern · Techso Group** (Technopark, Casablanca) · March 2024

- Web application pentesting following the OWASP methodology.
- Identified vulnerabilities and wrote security recommendations.

---

## `> ctf & achievements`

Playing with **R3D HUNT3RS** ([team page](https://www.linkedin.com/company/r3d-hunt3rs)), where I'm team leader.

| Competition | Result | Proof |
|:--|:--|:--|
| 🥇 **CYBERIA 2026 CTF** (Club Informatique A&M / Gadz'IT, ENSAM Meknes) | **1st place** | [Announcement](https://lnkd.in/p/eDSZEpHx) |
| 🏆 **MACC 2026**, Morocco Academia Cyber Competition, qualifications | **Top 8** among 1,071 teams | [Announcement](https://lnkd.in/p/efszFmFX) |
| 🏆 **MACC 2026**, national final | **Top 20** nationally | [Announcement](https://lnkd.in/p/eGiwFW_D) |

**Also played:** IDEH CTF 2026 (INPT) · MCSC CTF 2026 (ENSIAS) · ENSET Challenge CTF 2026 · NullHat Morocco 2025, EliteSec CTF (UM6P / 1337 Benguerir)

---

## `> certifications`

| Certification | Status |
|:--|:--|
| **CRTA**, Certified Red Team Analyst (Cyberwarfare) | 🟡 **In progress** |
| Ethical Hacker (Cisco) | ✅ Completed |
| Cybersecurity Essentials (Cisco × ISTA) | ✅ Completed |
| CCNA 1: Introduction to Networks | ✅ Completed |
| CCNA 2: Switching, Routing & Wireless Essentials | ✅ Completed |
| CCNA 3: Enterprise Networking, Security & Automation | ✅ Completed |

---

## `> education`

| Period | Program |
|:--|:--|
| 2025 – 2027 | **Master's in Cybersecurity of Networks & Information Systems**, Université Moulay Ismail, Faculty of Sciences, Meknes |
| 2024 – 2025 | Professional Bachelor's in Cybersecurity & Intelligent Systems Engineering, EST Casablanca |
| 2022 – 2024 | Specialized Technician Diploma in Digital Infrastructure (Cybersecurity option), ISTA Khémisset |

---

<div align="center">

📫 Open to **PFE opportunities** in pentesting / red teaming. Feel free to reach out.

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:ff2a2a,50:7a0f0f,100:0d1117&section=footer" width="100%" alt="" />

</div>
