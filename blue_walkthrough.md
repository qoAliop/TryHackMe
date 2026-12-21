# TryHackMe — Blue

**Provenance:** My lab run reached reconnaissance and then timed out. The account name and flags below are from public writeups.

## Reconnaissance

The room asked how many ports below `1000` were open, so I started with that range. Service detection also helped identify which open port was running SMB. My notes record the result; this is an equivalent scan.

```bash
IP='LAB_IP'
nmap -sT -sV -p 1-999 "$IP"
```

Three TCP ports below 1000 were open: `135`, `139`, and `445`. The room covers `MS17-010` (EternalBlue), a vulnerability in SMBv1. A published scan identified its lab instance as Windows 7 Professional SP1.

Port `445` identified the SMB service. An open port alone does not tell you whether the patch is installed.

## Published answers

The non-default user is `Jon`.

| Flag | Location | Value |
|---|---|---|
| 1 | `C:\flag1.txt` | `flag{access_the_machine}` |
| 2 | `C:\Windows\System32\config\flag2.txt` | `flag{sam_database_elevated_access}` |
| 3 | `C:\Users\Jon\Documents\flag3.txt` | `flag{admin_documents_can_be_valuable}` |

## Takeaway

Remove SMBv1 where possible and restrict SMB access to systems that need it. The room demonstrates why a legacy file-sharing service should not be broadly reachable.
