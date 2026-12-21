# TryHackMe – Madness

**Provenance:** Lab notes. I checked the room-image clue separately; the flags below are from my notes.

## Reconnaissance

I started with a scan to see where the room's clues might be hosted. It showed Apache on `80`, so I opened the site and checked the page source. This TCP connect example does the same service discovery without needing raw-socket privileges:

```bash
IP='LAB_IP'
nmap -Pn -sT -sV "$IP"
```

- Open ports: SSH (22) and HTTP (80, Apache).
- Web page source contains comment: `<!-- They will never find me -->` pointing to a broken image `thm.jpg`.

## Steganography / Hidden directory

The page source pointed to `thm.jpg`, but the browser couldn't display it. I checked the local file type and then read its first eight bytes to see whether the file header matched the extension:

```bash
file thm.jpg
xxd -l 8 thm.jpg
```

The first eight bytes were the PNG signature, despite the `.jpg` name. That mismatch is the evidence behind the header correction in the next step.

- `thm.jpg` has PNG magic bytes (`89 50 4e 47`) instead of JPEG. Fix header to `FF D8 FF E0 00 10 41 46` → valid JPEG.
- The image reveals a hidden directory: `/th1s_1s_h1dd3n`.
- The hidden page's number is `73`. The repaired image contained `hidden.txt`; ROT13 turns the username `wbxre` into `joker`.
- A different clue was stored in the image on the TryHackMe room page.

## Flags recorded in the lab notes

| File | Flag |
|---|---|
| `user.txt` | `THM{d5781e53b130efe2f94f9b0354a5e4ea}` |
| `root.txt` | `THM{5ecd98aa66a6abb670184d7547c8124a}` |

The privileged binary was an old SUID build of GNU Screen (`4.5.0`). Keep privileged packages patched and remove SUID from binaries that do not need it.
