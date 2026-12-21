# TryHackMe: Dunkle Materie — Ransomware Investigation with ProcDOT

**Room:** Dunkle Materie  
**Topic:** Host/network forensics, ProcDOT, ransomware triage

**Provenance:** Lab notes. The executable path, user-agent, Cisco Umbrella response, wallpaper-change PID, and mounted-drive registry key were checked independently.

## Scenario

A Sales-department machine storing customer data triggered a firewall alert after contacting suspicious domains with base64-encoded data. The machine was later confirmed to be infected with ransomware. The investigation correlates:

- A Procmon CSV export of host activity
- A PCAP of network traffic

using **ProcDOT**.

## Analysis overview

1. Load the Procmon CSV and PCAP into ProcDOT.
2. Look for suspicious process names and lineage.
3. Identify masqueraded processes.
4. Follow network connections to C2 domains.
5. Inspect TCP streams in Wireshark for user-agent and blocked requests.
6. Inspect registry changes for wallpaper and mounted-drive artifacts.
7. Research domains/IPs to identify the ransomware family.

### Checking the packet evidence

ProcDOT linked the suspicious process to outbound HTTP traffic. The next question was what the process contacted, so this offline example filters for `POST` requests and shows the destination IP, host, and user-agent together:

```bash
PCAP='/path/to/capture.pcap'
tshark -r "$PCAP" -Y 'http.request.method == "POST"' -T fields \
  -e frame.number -e ip.dst -e http.host -e http.user_agent
```

Compare the host and user-agent columns with the answers below. Use the ProcDOT graph and Procmon rows for parent processes, PIDs, and registry changes; the packet capture cannot verify those host-only observations.

## Key findings

- Malicious executable: `exploreer.exe` (masquerading as `explorer.exe`)
- It executed from a user Temp directory, which is not a legitimate location for `explorer.exe`.
- Two processes were spawned from the malicious executable.
- The second instance communicated with external domains over HTTP POST.
- Registry changes showed a wallpaper bitmap and a mounted `Z:` drive.
- A Cisco security service blocked one malicious domain.

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Two PIDs spawned from the malicious executable | `8644,7128` |
| 2 | Full path where ransomware initially executed | `c:\users\sales\appdata\local\temp\exploreer.exe` |
| 3 | Two C2 domains | `mojobiden.com,paymenthacks.com` |
| 4 | IPs of the malicious domains | `146.112.61.108,206.188.197.206` |
| 5 | User-agent used for C2 transfer | `Firefox/89.0` |
| 6 | Cloud security service that blocked a malicious domain | `Cisco Umbrella` |
| 7 | Bitmap set as desktop wallpaper | `ley9kpi9r.bmp` |
| 8 | PID that attempted to change the wallpaper | `4892` |
| 9 | Registry key path for mounted drive | `HKLM\SYSTEM\MountedDevices\DosDevices\Z:` |
| 10 | Ransomware used in the attack | `BlackMatter Ransomware` |

## Notes

- `mojobiden.com` was associated with command-and-control style traffic.
- `paymenthacks.com` was associated with outbound data transfer.
- One domain was blocked by Cisco Umbrella, returning an HTTP 403 response.
- The wallpaper bitmap was stored under the registry path `HKCU\Control Panel\Desktop\Wallpaper`.
- The mounted drive was recorded under `HKLM\SYSTEM\MountedDevices\DosDevices\Z:`.
- External research on the C2 indicators identifies the ransomware as **BlackMatter**.
