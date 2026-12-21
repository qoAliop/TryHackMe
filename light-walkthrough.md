# TryHackMe — Light

**Provenance:** Lab notes. The flag below was recorded during my run.

## Service check

The lab exposed a service on `1337`, but the port number didn't tell me what protocol it used. I opened a plain TCP connection to read the initial prompt before sending any input. This example makes the same connection:

```bash
IP='LAB_IP'
nc "$IP" 1337
```

The initial prompt asked for a username. That established that this was an interactive TCP service rather than a website. The subsequent database finding is summarized below.

## Findings

The service on TCP port `1337` accepted a username and returned account data. Its SQLite lookup incorporated user input into the query. The lab demonstrated that this let a client reach records outside the intended lookup, including records in `admintable`.

## Recorded answers

| Question | Answer |
|---|---|
| Admin username | `TryHackMeAdmin` |
| Admin password | Omitted from the public notes |
| Flag | `THM{SQLit3_InJ3cTion_is_SimplE_nO?}` |

Use parameterized queries and keep privileged records outside the lookup's database permissions. A username lookup should never return stored passwords.
