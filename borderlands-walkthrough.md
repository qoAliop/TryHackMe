# TryHackMe — Borderlands

**Provenance:** Lab notes. The four flags below were recorded during my run.

## Reconnaissance

I started with a full TCP scan because I didn't know which ports the lab exposed. When it showed only `22` and `80`, I ran version detection on those two ports. Port `80` was HTTP, so I used Gobuster there to map the web portal's routes.

```bash
IP='LAB_IP'
WORDLIST='/path/to/common.txt'
nmap -Pn -p- "$IP"
nmap -Pn -sV -p22,80 "$IP"
gobuster dir -u "http://$IP/" -w "$WORDLIST"
```

Port `22` showed OpenSSH and port `80` showed nginx. The web app was the public entry point; the router's services were not part of that first scan.

## Findings

The room crosses three trust boundaries: a public web application, an internal router, and traffic between internal systems.

- **Application keys:** The three lab keys came from the web application, Git history, and the Android APK. The keys are omitted from these notes.
- **Web application:** An API query used untrusted input in SQL and ran with excessive database privileges. The app's network access reached the router's management services.
- **Router:** The router ran a compromised build of vsftpd. Its routing peers also accepted unauthorized route announcements. UDP and TCP traffic each carried a distinct flag.

## Checking the saved packet capture

I saw UDP port `4444` and TCP port `5555` in the saved capture. Since the room asked for one flag from each protocol, I filtered on those two ports to separate the relevant packets from the rest of the traffic. Substitute the name of your saved capture in this example.

```bash
tshark -r capture.pcap -Y 'udp.port == 4444 || tcp.port == 5555'
```

In Wireshark, use **Follow → TCP Stream** for the TCP result and inspect the UDP datagram separately. This keeps the two flags tied to their respective protocols.

## Recorded flags

| Stage | Flag |
|---|---|
| Web application | `{FLAG:Webapp:48a5f4bfef44c8e9b34b926051ad35a6}` |
| Router1 | `{FLAG:Router1:c877f00ce2b886446395150589166dcd}` |
| UDP traffic | `{FLAG:UDP:3bb271d020df6cbe599a46d20e9fcb3c}` |
| TCP traffic | `{FLAG:TCP:8fb04648d6b2bd40af6581942fcf483e}` |

## Takeaways

Rotate keys exposed in client code or Git history. Use parameterized queries and restricted database roles. Isolate routing and management services from application networks, and apply prefix filters to routing peers.
