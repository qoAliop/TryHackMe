# TryHackMe — Team

**Provenance:** Lab notes. The flags below were recorded during my run.

## Reconnaissance

I scanned the lab IP to identify its services. Nmap reported FTP (`21`), SSH (`22`), and HTTP (`80`). The application used `team.thm` as a virtual host, so I used `curl --resolve` to request the named site at the lab IP without changing system DNS.

```bash
IP='LAB_IP'
nmap -sV "$IP"
curl -sS --resolve "team.thm:80:$IP" http://team.thm/
```

Once I could reach `team.thm`, I used Gobuster to list pages. When the `/scripts/` directory came up, I narrowed the next scan to that path and included script and backup extensions to see what was stored there. These commands assume `team.thm` already resolves locally to the lab IP.

```bash
WORDLIST='/path/to/common.txt'
gobuster dir -u http://team.thm/ -w "$WORDLIST" -x php,html,txt
gobuster dir -u http://team.thm/scripts/ -w "$WORDLIST" -x txt,php,old,bak,sh
```

The second listing showed the active script alongside an old copy.

## Findings

1. The main site `team.thm` exposed an old script alongside its active files. The old copy contained FTP credentials; FTP notes identified the `dev.team.thm` virtual host.
2. The development site let its PHP page selector read unintended local files. The SSH daemon configuration contained a private key in comments.
3. Two separate privilege boundaries failed: Dale could run an unsafe delegated script as Gyles, and Gyles could modify a script run by root.

## Recorded flags

| File | Flag |
|---|---|
| `user.txt` | `THM{6Y0TXHz7c2d}` |
| `root.txt` | `THM{fhqbznavfonq}` |

Keep retired scripts out of the web root, restrict file selection to an explicit allowlist, and make privileged scripts and their parent directories writable only by the accounts that administer them.
