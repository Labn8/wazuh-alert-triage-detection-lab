# Investigation report

Host: `win-endpoint` · Account: `user1` · Date: 23 December 2026

| Event | Level | Finding | Verdict |
|---|---|---|---|
| PowerShell policy test script in Temp (rule 92213) | 15 | PowerShell opened from Windows Terminal | False positive |
| Second critical alert | 15 | Reported as the same as above; details not reviewed | Provisional |
| `curl` to `<server-ip>:4444` (found in Sysmon) | n/a | Run from the same PowerShell session | Authorised lab test |
| `sdbinst.exe -m -bg` (rule 92058, 13 alerts) | 12 | 1 checked: started by PcaSvc as SYSTEM | 1 likely false positive, 12 pending |
| Command writing to `exfiltr8.log` (rule 100111) | not seen | Writes "lab test" to a file | Consistent with lab test, unconfirmed |
| 2 failed logins on test account (event 4625) | not confirmed | Wrong password (0xc000006a), logon type 3 | Benign true positive |
| 2 failed logins on `user1` | not confirmed | Bad user name or password | Likely benign, unconfirmed |
| `net user`, `net localgroup administrators` | 3 | Discovery commands | Authorised lab test |
| Test account deletion (rule 92033) | 3 | Labelled discovery, actually a deletion | Authorised cleanup |
| `whoami /all`, `ipconfig /all` | none | In Sysmon, no matching alert found | Detection gap |
| Retest with rule 100120 | 3 | One alert per command | Gap closed |

## Not yet done
- Verify the 12 remaining rule 92058 alerts and the second critical alert
- Confirm the `exfiltr8.log` command and the `user1` failed logins
- Analyse medium and low severity alerts
- Split rule 100120 so each command maps to its own MITRE technique

## Lessons
- Severity shows which rule matched, not whether a host is compromised.
- Read the command line, not only the rule description.
- No alert does not mean no activity.
