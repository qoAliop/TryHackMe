# TryHackMe – VulnNet: Internal

**Provenance:** Partial lab run. The services, internal, and user flags were recorded locally. Root access was not obtained.

## Reconnaissance

The scan showed NFS on `2049`. Once I knew NFS was available, I checked which directories the server advertised; that listed `/opt/conf`. The commands below reproduce those two checks using the ports in my notes.

```bash
IP='LAB_IP'
nmap -sT -sV -p 22,111,139,445,873,2049,6379,9090 "$IP"
showmount -e "$IP"
```

The first command checks the ports recorded in the lab notes. The second lists advertised NFS exports; `/opt/conf` was the relevant entry.

- Open ports: 22 (SSH), 111 (RPC), 139/445 (SMB), 873 (rsync), 2049 (NFS), and 6379 (Redis). Port 9090 appeared filtered.
- SMB share `shares` contains `services.txt`, `data.txt`, `business-req.txt`.
- The NFS export `/opt/conf` exposed service configuration, including `redis.conf`.

## Flags
- **Services flag** (`services.txt`): `THM{0a09d51e488f5fa105d8d866a497440a}`
- **Internal flag** (Redis key "internal flag"): `THM{ff8e518addbbddb74531a724236a8221}`

- **User flag** (`user.txt`): `THM{da7c20696831f253e0afaca8b83c07ab}`

## Findings

Secrets exposed by NFS and Redis crossed service boundaries: Redis data contained rsync credentials, and rsync access exposed a local account's files. Restrict each service independently and avoid storing reusable credentials in data accessible to other services.

The room has a later stage involving TeamCity. I did not reach it or record the root flag.
