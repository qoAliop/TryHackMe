# TryHackMe — Operation Slither

**Provenance:** Lab notes. I checked that all three recorded Base64 artifacts decode to the corresponding flags. The account names and platform links come from the lab notes.

## Investigation

1. A forum post about the fictional TryTelecomMe breach was signed by `v3n0mbyt3_`. A reply on the account's Threads profile contained the first flag and identified `_myst1cv1x3n_`.
2. The second operator's Instagram profile linked to SoundCloud. The description of the track **Prototype2** contained the second flag, and the follower list pointed to `sh4d0wF4NG`.
3. The third operator also used GitHub. A committed Terraform state file contained the third encoded flag.

## Checking the encoded clues

The Threads reply looked like Base64, so I decoded it to check whether it contained the first flag. I used the same check on the encoded text from the SoundCloud and GitHub clues.

```bash
printf '%s' 'VEhNe3NsMXRoM3J5X3R3MzN0el80bmRfbDM0a3lfcjNwbDEzcyF9' | base64 -d
```

The decoded text is the flag itself; compare it with the matching row below.

## Answers

| Task | Finding | Flag |
|---|---|---|
| The Leader | `v3n0mbyt3_` also used Threads | `THM{sl1th3ry_tw33tz_4nd_l34ky_r3pl13s!}` |
| The Sidekick | Second operator: `_myst1cv1x3n_` | `THM{s0cm1nt_00ps3c_f1ng3r_m1scl1ck}` |
| The Last Operator | Third operator: `sh4d0wF4NG`; other platform: GitHub | `THM{sh4rp_f4ngz_l34k3d_bl00dy_pw}` |

Public profile links and reused handles can connect otherwise separate accounts. Terraform state should be stored in a restricted backend and kept out of public repositories.
