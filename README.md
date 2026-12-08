# CTF Portfolio

My CTF writeups — documenting how I think through and solve security challenges.

## About Me

Cybersecurity student at Arkansas Tech University, graduating May 2028. I build
hands-on security skills through CTF labs — recon, exploitation, and
privilege escalation — and document my process to show how I think, not just
what I found. Looking for an entry-level IT role where I can keep learning
and start contributing from day one.

## Skills Shown

| Skill | Where I used it |
|-------|-----------------|
| Network recon (arp-scan, Nmap) | FirstBlood, Mercury, Kioptrix 2, Kioptrix 1 |
| Vulnerability scanning (Nikto) | FirstBlood |
| Web directory enumeration (Dirb) | Mercury |
| SQL injection (manual + sqlmap) | Mercury, Kioptrix 2 |
| Command injection + reverse shells | Kioptrix 2 |
| Local kernel exploit compilation | Kioptrix 2 |
| Service enumeration (SMB/NetBIOS) | Kioptrix 1 |
| Exploitation via Metasploit | Kioptrix 1 |
| Credential attacks (Hydra) | FirstBlood |
| Manual testing with Burp Suite | Jangow |
| Linux privilege escalation (sudo misconfig, GTFOBins, PATH hijack) | FirstBlood, Mercury |
| Evidence-based reporting | FirstBlood, Mercury, Kioptrix 2, Kioptrix 1, Jangow |

## Writeups

| CTF | Difficulty | Key skills | Link |
|-----|-----------|------------|------|
| FirstBlood | Beginner | Recon, brute force, privilege escalation chain | [FirstBlood.md](FirstBlood.md) |
| Mercury | Beginner | SQL injection, credential leakage, sudo PATH hijack | [Mercury.md](Mercury.md) |
| Kioptrix Level 2 | Beginner | SQLi auth bypass, command injection, reverse shell, kernel exploit | [Kioptrix2.md](Kioptrix2.md) |
| Kioptrix Level 1 | Beginner | SMB enumeration, Metasploit, remote root exploit | [Kioptrix1.md](Kioptrix1.md) |
| Jangow | Beginner | Manual parameter testing, command injection, credential discovery | [Jangow.md](Jangow.md) |

More writeups added as I complete them.

## How to Read These

Each writeup follows the same structure: recon, foothold, privilege
escalation, lessons learned, and defensive fixes. Screenshots for each CTF
live in that CTF's own screenshots folder.

## Tools

Nmap, arp-scan, Nikto, Dirb, sqlmap, Hydra, Burp Suite, SSH, FTP, Netcat, GCC, searchsploit, Metasploit, GTFOBins

## Disclaimer

All work shown here was performed in legal, isolated lab environments as
part of coursework, with instructor approval to publish.
