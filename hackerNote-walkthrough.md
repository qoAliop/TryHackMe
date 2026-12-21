# TryHackMe — hackerNote

**Provenance:** Partial lab notes with the open ports checked independently. Neither flag value was recorded.

## Reconnaissance

I scanned the lab IP to see which services were exposed. Nmap showed HTTP on `80` and `8080`; I used Gobuster on port `80` to see what pages the site served and distinguish page routes from API routes. Set `IP` to the room machine's address and `WORDLIST` to a local directory wordlist. The example uses a TCP connect scan, which doesn't require raw-socket privileges.

```bash
IP='LAB_IP'
WORDLIST='/path/to/common.txt'
nmap -sT -sV -p- "$IP"
gobuster dir -u "http://$IP/" -w "$WORDLIST"
```

Nmap identified SSH on `22` and the Go HTTP service on both `80` and `8080`. The web checks helped distinguish the page routes from the API. The sudo version and `pwfeedback` setting were separate findings; an HTTP banner could not establish either.

## What the lab showed

- TCP ports `22`, `80`, and `8080` were open.
- The application returned different status codes for known and unknown usernames. This lab run found `james`; the password-hint feature disclosed that his password combined a colour and a number.
- The notes page rendered before sign-in, but the notes API still required the `SessionToken` cookie. An authenticated note contained separate SSH credentials.
- The host's sudo configuration was affected by CVE-2019-18634 (`pwfeedback`).

## Flag status

| Flag | Location | Status |
|---|---|---|
| User | `/home/james/user.txt` | Value not recorded |
| Root | `/root/root.txt` | Value not recorded |

## Takeaways

Return a consistent response for unknown and known accounts, enforce access control in the API, and avoid storing credentials in application notes. Keep sudo patched.
