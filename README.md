# Detecting an RDP Brute-Force Attack with Wazuh SIEM

> **Status:** Lab decommissioned. The write-up, raw event evidence and screenshots are kept here as the record of the investigation.

A home SOC lab in which I simulated password guessing against a Windows 11 host over RDP, then investigated the resulting Windows Security events in Wazuh SIEM, mapped the activity to MITRE ATT&CK and wrote it up as an incident report.

**Skills shown:** SIEM log analysis · Windows Event ID 4625 · logon types and NTLM status codes · MITRE ATT&CK mapping · incident reporting

📄 **[Read the incident report](incident-report.md)**

---

## Lab architecture

Three virtual machines on an isolated internal network (192.168.100.0/24):

| Role | OS | IP |
|------|----|----|
| Attacker | Kali Linux | 192.168.100.20 |
| Victim | Windows 11 (Wazuh agent) | 192.168.100.10 |
| SIEM | Ubuntu Server + Wazuh manager | 192.168.100.5 |

![Architecture](screenshots/architecture.png)

The Windows 11 host ran the Wazuh agent, which forwarded the Windows Security event log to the Wazuh manager.

![Agent active](screenshots/agent-active.png)

---

## Attack simulation

20 RDP logins with a wrong password were sent from Kali to the Windows host:

```bash
for i in {1..20}; do
  xfreerdp3 /cert:ignore /v:192.168.100.10 /u:testuser /p:WrongPassword123
done
```

![RDP brute-force execution](screenshots/rdp-bruteforce-execution.png)

---

## Detection and analysis

Each attempt produced a Windows **Event ID 4625** (failed logon), which Wazuh raised as **rule 60122** ("Logon failure – unknown user or bad password", level 5).

![4625 alerts in Wazuh](screenshots/4625-spike-detection.png)

Key fields from the raw event:

| Field | Value | What it tells me |
|-------|-------|------------------|
| `ipAddress` | 192.168.100.20 | Single external source (the Kali host) |
| `workstationName` | kali | Attacker hostname leaked in the auth request |
| `targetUserName` | testuser | One account targeted repeatedly |
| `logonType` | **3** (network) | RDP with Network Level Authentication authenticates over the network *before* the session starts, so failures log as type 3, not type 10 |
| `authenticationPackageName` | NTLM | NTLM authentication via NLA |
| `status` / `subStatus` | 0xC000006D / **0xC000006A** | The account exists and the password was wrong. A non-existent account would show 0xC0000064 |

![4625 event details](screenshots/4625-event-details.png)

**Assessment:** 20 failures against one existing account from one source in about one second is automated password guessing, not a user mistyping. No successful logon (Event ID 4624) followed from that source.

**MITRE ATT&CK:** [T1110.001 – Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/). Wazuh's default rule mapped each single failure to T1078/T1531. The brute-force mapping comes from my analysis of the pattern, not from the per-event rule.

---

## Limitations and what I'd do next

- **No correlation alert was captured.** The evidence shows individual failure alerts (rule 60122). I didn't capture a frequency-based alert proving the SIEM flagged the *pattern*. Next time I'd confirm Wazuh's built-in multiple-failure rule fires, or write a custom rule with a `frequency`/`timeframe` threshold keyed on the same source IP, and commit it to this repo.
- **Single source, single user.** A real attack might be password spraying (one password, many users) or distributed across IPs. I'd test detections for both.
- **No follow-up checks.** I'd add a query for a 4624 success from the same source after the failures. That pairing is the high-severity signal.
- **No response tested.** I'd enable an account lockout policy and confirm the lockout event (4740) appears in Wazuh.

---

## Files

- [`incident-report.md`](incident-report.md): SOC-style incident report
- [`screenshots/`](screenshots/): evidence from the lab