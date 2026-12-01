# FirstBlood — CTF Writeup

**Course:** Cyber Defense I — Arkansas Tech University
**Target:** `firstblood.moody.csec.atu.edu` (192.168.1.142)
**Result:** Root access obtained. Flag captured.

> **AI disclosure:** AI was used during this engagement to help interpret tool
> output (e.g. Nikto results) and to generate candidate Hydra syntax, which was
> then reviewed and selected manually. AI was also used to help organize this
> writeup from raw notes. All commands below were run and verified by me.

---

## Executive Summary

This engagement found that the target host exposed a remote access service
(SSH on a non-default port) that was vulnerable to automated password
guessing. Once inside, weak file permissions and an overly broad `sudo` rule
allowed escalation through three accounts to full root access. An attacker
with this level of access could read, modify, or exfiltrate any data on the
host.

**Risk: High** — full system compromise achieved, starting from a guessable
SSH credential.

---

## Recon

**Step 1 — Host discovery**

```bash
sudo arp-scan 192.168.1.0-192.168.1.250
```

Scans the local subnet and maps IPs to MAC addresses. Result: host
`192.168.1.142` responded.

![ARP scan result](firstblood/screenshots/01-arp-scan.png)

**Step 2–4 — Web enumeration**

Browsed to `http://192.168.1.142`.

![FirstBlood landing page](firstblood/screenshots/FirstBloodWebpage.png)

The page instructs you to view the page source (`Ctrl+U`):

![Page source with hidden comment](firstblood/screenshots/SourcesCode.png)

This reveals an HTML comment pointing to `/rambo.html`, which tells you to
run a full port scan and Nikto against the web port.

![rambo.html hint page](firstblood/screenshots/ramboHTML.png)

**Why this matters:** the HTML comment is leftover developer content — exactly
the kind of thing a real recon step (viewing source) is meant to catch.

**Step 5 — Full port scan**

```bash
nmap -p- 192.168.1.142
```

A full scan (all 65535 ports) is run here specifically because a default Nmap
scan only checks the top ~1000 ports and would have missed the result below.

![Full port scan showing port 60022](firstblood/screenshots/nmapScan.png)

| Port | State | Service |
|------|-------|---------|
| 80/tcp | open | http |
| 60022/tcp | open | unknown |

**Step 6 — Service confirmation**

Port `60022` showed as "unknown" in the scan — Nmap did not confirm what was
listening there. Treating "port number looks like SSH" as proof would be a
mistake; the only solid confirmation was that attempting to connect to it on
that port returned an SSH banner/prompt, confirmed in the Hydra output below.

**Step 7 — Nikto scan**

```bash
nikto -h http://192.168.1.142
```

![Nikto scan output](firstblood/screenshots/niktoScan.png)

Used to check the web server for known issues. Result: mostly missing
security headers, plus confirmation the server runs `nginx/1.14.0 (Ubuntu)`.
No direct exploit path came from this — it was mainly a sanity check that
nothing else obvious was exposed on port 80.

---

## Foothold — SSH brute force

**Step 8 — Credential attack**

```bash
hydra -l johnny -P words.txt -v 192.168.1.142 ssh -s 60022 -t 4
```

![Hydra cracking SSH credentials](firstblood/screenshots/HydraCommand.png)

| Flag | Meaning |
|------|---------|
| `-l johnny` | single known username to test |
| `-P words.txt` | password wordlist to try |
| `-v` | verbose output |
| `ssh -s 60022` | target protocol and non-default port |
| `-t 4` | 4 parallel tasks |

**Where "johnny" came from:** the username was not guessed blindly — it
appeared as a directory/account reference on the web host during
enumeration (`johnnyrambo` listed in `/var/www/html`), which is why it was
the first username tested.

Result: valid credentials found — `johnny` / `Vietnam`.

```bash
ssh -p 60022 johnny@192.168.1.142
```

Confirms both that port 60022 is SSH and that the cracked credential works.

---

## Privilege Escalation Chain

This is the core of the engagement: **johnny → blood → sly → root**, each
step unlocked by a file a previous user could read.

### johnny → blood

```bash
cat /etc/nginx/sites-enabled/default | grep -v "#"
```

![Reading the Nginx config](firstblood/screenshots/Blood-cat-Nignx-sites-enabled.png)

`johnny`'s home directory contained a README pointing to the Nginx config.
Reading the config revealed the web root (`/var/www/html`) — **this
confirms where files are served from, nothing more; it is not a privilege
indicator by itself.**

```bash
cd /var/www/html
cat README.txt
```

![Web root README](firstblood/screenshots/Blood-var-www-html-cat-README.png)

```bash
find / -type f -readable 2>/dev/null | grep README.txt
```

![Finding readable README files](firstblood/screenshots/Blood-find-grep-README.png)

That search turned up `/opt/README.txt`, which contained the next credential:

```bash
cat /opt/README.txt
```

![Credential for blood](firstblood/screenshots/Blood-cat-opt-README.png)

```
username: blood
password: HackThePlanet2020!!
```

```bash
su - blood
cat README.txt
```

![blood's home README](firstblood/screenshots/BloodREADME.png)

### blood → sly (credential found, access not yet proven)

`blood`'s README pointed to `/home`, which lists other accounts, including
`sly`. `sly`'s directory could be entered, but `README.txt` inside it could
**not** be read directly — permission denied. This is an important
distinction: **being able to `cd` into a directory does not mean you can
read every file in it.**

```bash
cat README_FIRST.txt
```

![README_FIRST explaining sudo -l](firstblood/screenshots/Home-Sly-README_FIRST.png)

This explained the next move: check what commands `blood` is allowed to run
as another user.

```bash
sudo -l
sudo -u sly /bin/cat /home/sly/README.txt
```

![Using sudo -u sly to read the protected file](firstblood/screenshots/Home-Sly-bin-cat-README.png)

This runs the one allowed command *as sly*, bypassing the need for `sly`'s
own password just to read that one file. The file contained:

```
password: SylvesterStalone
hint: check https://gtfobins.github.io/
```

### sly → root

```bash
find . -exec /bin/sh \; -quit
su - sly
```

![Getting a temporary shell and switching to sly](firstblood/screenshots/home-sly-find-.-exec-bin-sh-;-quit.png)

```bash
sudo -l
```

Result: `sly` has passwordless `sudo` rights over `/usr/bin/ftp` (`(ALL)
NOPASSWD: /usr/bin/ftp`).

**Why this matters:** the vulnerability isn't that FTP exists — it's that
`sly` can run FTP *as root* via `sudo`, and FTP has a built-in shell-escape
command. That combination is what GTFOBins documents.

```bash
sudo /usr/bin/ftp
```

![Launching ftp with sudo](firstblood/screenshots/sly-usr-bin-ftp.png)

```
ftp> !/bin/sh
```

![Shell escape giving root access](firstblood/screenshots/ftp-!-bin-sh.png)

The `!` command inside the FTP client drops to a shell — and since FTP was
launched via `sudo`, that shell inherits root privileges.

```bash
# cd /root
# ls
# cat README.txt
```
![Flag captured](firstblood/screenshots/bash-cat-README.png)
Root shell confirmed. Flag captured.

---

## Key Lessons

| Mistake (first attempt) | Correction |
|---|---|
| Wrote "I used Nmap" / "I used cat" | Record the **exact command**, flags, and target every time — needed for reproducibility |
| Assumed port 60022 = SSH from the number alone | Confirm services through an actual connection attempt or service-detection scan |
| Combined multiple discoveries into one step | Split steps where a new result changes the next decision |
| Said `root /var/www/html` implied root access | Nginx's `root` directive means *web file path*, not system privilege |
| Jumped straight to "escalate to root" as the next step after finding a password | State what the credential *proves* first (that it works), then what it *enables* |

## Fix / Defensive Recommendations

If this were a real environment, the fixes are:

- **SSH:** disable password auth; use key-based auth only, and enforce
  account lockout / rate limiting against brute force.
- **File permissions:** credentials should never sit in a plaintext,
  world-readable README. Rotate any exposed passwords immediately.
- **sudo rules:** avoid blanket `NOPASSWD` grants on binaries with
  known shell-escape behavior (see GTFOBins) — if `ftp` access is required,
  restrict it or use a wrapper that can't spawn a shell.
- **Principle of least privilege:** no account in this chain needed the
  access it had to do its actual job.
