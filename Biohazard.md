# TryHackMe — Biohazard

**Room type:** Resident Evil–themed puzzle CTF.

**Provenance:** Lab notes. The item flags and root flag below are the values recorded in my notes.

---

## Answers

### Task 1 — Introduction
| Question | Answer |
|---|---|
| How many open ports? | **3** |
| What is the team name in operation? | **STARS Alpha Team** |

### Task 2 — Items
| Question | Answer |
|---|---|
| Emblem flag | `emblem{fec832623ea498e20bf4fe1821d58727}` |
| Lock pick flag | `lock_pick{037b35e2ff90916a9abf99129c8e1837}` |
| Music sheet flag | `music_sheet{362d72deaf65f5bdc63daece6a1f676e}` |
| Gold emblem flag | `gold_emblem{58a8c41a9d08b8a4e38d02a4d7ff4843}` |
| Shield key flag | `shield_key{48a7a9227cd7eb89f0a062590798cbac}` |
| Blue gem flag | `blue_jewel{e1d457e96cac640f863ec7bc475d48aa}` |
| FTP username | **hunter** |
| FTP password | **you_cant_hide_forever** |

### Task 3 — FTP puzzle
| Question | Answer |
|---|---|
| Hidden directory mentioned by Barry | **/hidden_closet/** |
| Password for the encrypted file | **plant42_can_be_destroy_with_vjolt** |
| Helmet key flag | `helmet_key{458493193501d2b94bbab2e727f8db4b}` |

### Task 4 — SSH
| Question | Answer |
|---|---|
| SSH login username | **umbrella_guest** |
| SSH login password | **T_virus_rules** |
| STARS Bravo team leader | **Enrico** |

### Task 5 — Final showdown
| Question | Answer |
|---|---|
| Where you found Chris | **jailcell** |
| Who is the traitor | **weasker** |
| Login password for the traitor | **stars_members_are_my_guinea_pig** |
| Name of the ultimate form | **Tyrant** |
| Root flag | **3c5794a00dc56c35f2bf096571edf3bf** |

---

## 1. Recon

I started with just the lab IP, so I scanned all TCP ports and checked service versions to see what was running.

```bash
IP='LAB_IP'
nmap -sV -p- "$IP"
```

Open ports:

```
21/tcp  ftp   vsftpd 3.0.3
22/tcp  ssh   OpenSSH 7.6p1 Ubuntu 4ubuntu0.3
80/tcp  http  Apache httpd 2.4.29 (Ubuntu)
```

3 open ports. The index page title is *Beginning of the end* and the story names the
operation team: **STARS Alpha Team**.

## 2. Web enumeration

Nmap showed an HTTP service on port `80`. I used Gobuster to list the directories on that site; the results gave me the mansion routes to explore. `WORDLIST` is the path to a local directory wordlist, such as SecLists' `Web-Content/common.txt`.

```bash
WORDLIST='/path/to/common.txt'
gobuster dir -u "http://$IP/" -w "$WORDLIST"
```

The site is a walk-through of the mansion. Each page is simply a directory, and the
clues are hidden in HTML comments (base64 / ROT13) or as linked pages.

Starting from `/`, follow:

- `/mansionmain/` → comment points to `/diningRoom/`
- `/diningRoom/` → comment is base64 → `/teaRoom/`
- `/teaRoom/` → Barry gives the **Lockpick**
- `/artRoom/MansionMap.html` → lists all rooms
- `/diningRoom2F/` → ROT13 comment points to the blue gem on the first floor

The emblem, blue gem, and shield key are in `emblem.php`, `sapphire.html`, and `the_great_shield_key.html` under `/diningRoom/`. The lock pick is at `/teaRoom/master_of_unlock.html`.

`/barRoom/` and `/attic/` are locked doors; submit the lock pick / shield key flag
to the form on each page.

The bar room contained a piano and a note that looked like Base32. I decoded it to see what the piano expected.

```bash
printf '%s' 'NV2XG2LDL5ZWQZLFOR5TGNRSMQ3TEZDFMFTDMNLGGVRGIYZWGNSGCZLDMU3GCMLGGY3TMZL5' | base32 -d
```

Submit it to the piano. The secret bar room exposes `gold_emblem{...}`. Refresh and
use the emblem in the slot, then use the **gold emblem** to get a Vigenère message
keyed with `rebecca`, which points to the shield key.

Unlock the attic with the shield key to get `crest 4`; unlock the armor room to get
`crest 3`; the gallery note has `crest 2`; the tiger statue (submit the blue gem)
gives `crest 1`.

Crest decoding chain:

- Crest 1: base64 → base32
- Crest 2: base32 → base58
- Crest 3: base64 → binary → hex → base64
- Crest 4: base58 → hex → base64

Join the four resulting Base64 fragments and decode them to read the lab FTP credentials.

## 3. FTP and the helmet key

Files: `001-key.jpg`, `002-key.jpg`, `003-key.jpg`, `helmet_key.txt.gpg`,
`important.txt`.

The three JPEGs came with the helmet-key puzzle. I checked the second image's metadata for a clue and listed the third file as an archive to see whether it had another piece.

```bash
exiftool 002-key.jpg
unzip -l 003-key.jpg
```

Look at the comment field in the second image and the filename listed inside the third image's archive.

Barry's note mentions the **/hidden_closet/** door.

The three JPEGs hide fragments of a Base64 string in different places: embedded data in `001-key.jpg`, a metadata comment in `002-key.jpg`, and an appended archive in `003-key.jpg`. Decoding the combined string gives the supplied passphrase for `helmet_key.txt.gpg`.

## 4. Hidden closet and SSH

The helmet key opens the hidden closet, which holds `MO_DISK1.txt` and `wolf_medal.txt`. The study room's `doom.tar.gz` contains `eagle_medal.txt`. The wolf and eagle medals contain the SSH password and username, respectively.

## 5. Chris, the traitor, and root

In the home directory there is a hidden `.jailcell/chris.txt`:

```
Chris: ... I was locked in the Jail cell for a while.
       It seem that weasker is behind all this.
...
MO disk 2: albert
```

So Chris is found in the **jailcell**, and the MO Disk 2 key is `albert`.

The supplied key `albert` reveals the traitor's login details in `MO_DISK1.txt`. The account `weasker` had unrestricted sudo privileges. The root flag was recorded from `/root/root.txt`, and `weasker_note.txt` named the ultimate lifeform: the **Tyrant**.
