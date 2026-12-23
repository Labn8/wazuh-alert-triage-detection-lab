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

## Closing the detection gap

![Dashboard search with no results](screenshots/01-gap.png)
*Gap: no alert found for whoami or ipconfig.*

![Sysmon record of whoami](screenshots/02-sysmon-evidence.png)
*Evidence: Sysmon had recorded whoami (selected lines shown).*

![Two alerts from rule 100120](screenshots/03-rule-working.png)
*Fix: after adding the rule, each command raised an alert.*
