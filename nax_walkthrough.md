# TryHackMe – Nax Walkthrough

**Provenance:** Lab notes. The flags below are from my run.

## 1. Reconnaissance

I scanned the lab IP to identify exposed services. HTTP was open, and the HTTPS certificate pointed to Nagios, so I fetched the plain HTTP home page to look for the room's first clue:

```bash
IP='LAB_IP'
nmap -sV -T4 "$IP"
curl -fsS "http://$IP/"
```

- Open services: SSH (22), SMTP (25), HTTP (80), LDAP (389), and HTTPS (443).
- The HTTPS certificate named Nagios Enterprises. The home page gave the clue “Welcome to elements. Ag - Hg - Ta - Sb - Po - Pd - Hg - Pt - Lr”.

## 2. Decoding the hidden image path
- Converted the element symbols to their atomic numbers:
  `Ag(47) Hg(80) Ta(73) Sb(51) Po(84) Pd(46) Hg(80) Pt(78) Lr(103)`
- ASCII values → `/PI3T.PNg`

## 3. Steganography / Piet program
- Image metadata: Artist = “Piet Mondrian” (creator answer).
- The image is a Piet esoteric-language program, not LSB stego.
- The Piet interpreter `npiet` read a GIF conversion of the image and printed lab credentials.

The filename puzzle led to `PI3T.PNg`. The name suggested Piet, so the first check reads the image's Artist field. The metadata named Piet Mondrian, which supported treating the image as a Piet program. The second command runs it after converting the image to a local GIF named `piet.gif`.

```bash
exiftool -Artist PI3T.PNg
npiet piet.gif
```

## 4. Vulnerability identification
- The authenticated Nagios XI page reported version `5.5.6`. The room illustrates CVE-2019-15949 and the risk of granting elevated privileges to diagnostic components.

## 5. Flags
- `user.txt`: `THM{84b17add1d72a9f2e99c33bc568ae0f1}`
- `root.txt`: `THM{c89b2e39c83067503a6508b21ed6e962}`

