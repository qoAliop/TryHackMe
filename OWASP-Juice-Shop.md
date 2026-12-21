# TryHackMe — OWASP Juice Shop

**Provenance:** The flags below were recorded from Juice Shop's CTF notifications during my lab run. Published answer keys differ, so treat these as the values from this run.

## Reconnaissance and verification

I used the browser and Burp's HTTP history to link the app's visible actions to the requests they generated. A normal search revealed the `q` parameter, and reading Jim's review revealed the *Star Trek* reference.

I checked `/ftp/` to see what the application served there. When the directory listing showed `acquisitions.md`, I requested that file directly to verify the confidential document was readable.

```bash
URL='http://LAB_IP'
curl -fsS "$URL/ftp/"
curl -fsS "$URL/ftp/acquisitions.md"
```

For scored tasks I recorded the flag from the notification for the matching challenge. This mattered on Task 5.3 because two notifications appeared for the same request.

## Recorded answers

| Task | Question | Recorded answer |
|---|---|---|
| 2.1 | Administrator's email address | `admin@juice-sh.op` |
| 2.2 | Search parameter | `q` |
| 2.3 | Show referenced in Jim's review | `Star Trek` |
| 3.1 | Administrator login | `690fa3247a99d651e0b26f947baf0b79b4f404a9` |
| 3.2 | Bender login | `5ff5052e879e6fef64124e64c82c84ebc809c6c4` |
| 4.1 | Administrator password challenge | `ff4aebffe31b0ffdea9bdd0207a16a3c01ac6c56` |
| 4.2 | Jim's password reset | `3c3e2d6ef99b733b947e92f8e2a9ed08bf57ea63` |
| 5.1 | Confidential document | `8d2072c6b0a455608ca1a293dc0c9579883fc6a5` |
| 5.2 | MC SafeSearch login | `bb105418e73708ceccf1a7b2491f434b8f5230e4` |
| 5.3 | Forgotten Developer Backup | `dad737329153068527159005db4eb139e86e76ba` |
| 6.1 | Administration page | `71aeb3b0bf01cc6e488f0207bb62f79b41454a87` |
| 6.2 | Another user's basket | `e6982b34b6734ceadd28e5019b251f929a80b815` |
| 6.3 | Remove all five-star reviews | `78231b75c0b2180b7e964dcbb1ab3c3f58639f2e` |
| 7.1 | DOM XSS | `4a31a4fe0954199566e360a873802bf64d0d0a84` |
| 7.2 | Stored XSS | `c37da14686b69a220fd9febd09bb9593e7d0539f` |
| 7.3 | Reflected XSS | `305021787d3e9cd9cebc057a021c2504550bb3b6` |
| 8.1 | Score Board | `2614339936e8282e2f820f023d4d998a1f95e02a` |

The backup request in Task 5.3 triggered two separate notifications. The table records **Forgotten Developer Backup**; **Null Byte** was a separate challenge.

## What the tasks teach

- **Authentication:** Parameterized login queries, rate limiting, and high-entropy recovery tokens address different ways a login or reset can fail.
- **Sensitive files:** Confidential documents and development backups belong outside the public file-serving path.
- **Authorization:** Check object ownership and administrative permissions on the server for every relevant request.
- **Cross-site scripting:** Encode output for its context and use safe DOM APIs. Stored, reflected, and DOM XSS differ in where untrusted data enters the page.
