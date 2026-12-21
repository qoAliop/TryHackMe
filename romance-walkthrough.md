# TryHackMe — Romance & Co.

**Provenance:** Lab notes. The framework CVE was identified with outside research; the flags below were recorded during my run.

## Reconnaissance

Nmap showed a service on `3000`, so I requested its home page with headers to see what was serving it. The response looked like Next.js, so I searched the HTML for `/_next/static/` paths to corroborate that fingerprint.

```bash
IP='LAB_IP'
nmap -Pn -sT --top-ports 200 --open -T4 "$IP"
curl -sS -i --max-time 20 "http://$IP:3000/"
curl -sS --max-time 15 "http://$IP:3000/" |
  grep -oE '"/_next/static/[^"]+"' | sort -u
```

The scan showed SSH on `22` and HTTP on `3000`. The initial response and `/_next/static/` asset paths identified Next.js. The framework indicators alone did not establish that the deployed version was affected by the CVE.

## Findings

The site on port `3000` looked static, but its headers and page assets identified Next.js and React Server Components. The room illustrates CVE-2025-55182, an unauthenticated remote-code-execution vulnerability in affected React Server Components deployments.

The application ran as `daniel`. That account's sudo policy allowed root execution of a general-purpose Python interpreter without a password, turning an application compromise into a host compromise.

## Recorded flags

| Flag | Value |
|---|---|
| User | `THM{R34c7_2_5h311_3xpl017}` |
| Root | `THM{Pr1v_35c_47_175_f1n357}` |

Patch React and Next.js to supported releases and scope sudo rules to narrowly defined administrative tasks.
