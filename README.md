# Wazuh SOC Analyst Home Lab

Alert triage, attack simulation and a custom detection rule, using Wazuh and Sysmon on one Windows endpoint.

## What I practised
- Triaging alerts by severity
- Judging command lines, parent processes and accounts
- Simulating failed logins and discovery commands
- Finding activity logged by Sysmon that had no matching alert
- Writing and testing a custom Wazuh rule

## Highlight
`whoami /all` and `ipconfig /all` were logged by Sysmon, but my dashboard search found no alert. I added [rule 100120](rules/local_rules_100120.xml), reran the commands and got one alert for each.

## Contents
- [Investigation report](reports/investigation.md)
- [Detection rule](rules/local_rules_100120.xml)

Analysis was done with help from Claude, an AI assistant. All activity was in a lab. Names and addresses are placeholders.
