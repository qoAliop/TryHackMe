# TryHackMe — HA Joker CTF

**Provenance:** Partial lab notes with selected answers checked independently.

## Reconnaissance

I started with Nmap and found two HTTP services, on `80` and `8080`. I ran Gobuster on the main site to look for lab files. The second web service prompted for credentials, so I used `curl` to inspect the response headers and see which authentication scheme it advertised.

```bash
IP='LAB_IP'
WORDLIST='/path/to/common.txt'
nmap -sV -p- -T4 "$IP"
gobuster dir -u "http://$IP:80/" -w "$WORDLIST" -x php,html,txt
curl -sS -D - -o /dev/null "http://$IP:8080/"
```

The scan showed ports `22`, `80`, and `8080`. Gobuster on `80` found `secret.txt` and `phpinfo.php`. The unauthenticated response on `8080` showed the `WWW-Authenticate` header for Basic Authentication.

## Findings

HTTP was exposed on `80` and `8080`; the latter required Basic Authentication and hosted Joomla. An exposed backup contained a database dump. Later in the run, the web service account's LXD membership made the host's root filesystem accessible.

| Question | Answer or observation |
|---|---|
| Apache version | My scan reported `2.4.41`; the published answer sheet says `2.4.29`. |
| File with the conversation | `secret.txt` |
| Backend information page | `phpinfo.php` |
| User mentioned in the conversation | `joker` |
| Basic Authentication port | `8080` |
| Backup filename | `backup.zip` |
| Joomla super user | `admin` |
| Web service account | `www-data` |
| Privileged container-management group | `lxd` |
| User flag | Not captured in this run |
| Root flag | Host root filesystem reached; exact flag was not recorded and the reference redacts it |

## Takeaways

Keep backups and diagnostic pages out of the web root. Treat access to privileged container-management groups as equivalent to host administration.
