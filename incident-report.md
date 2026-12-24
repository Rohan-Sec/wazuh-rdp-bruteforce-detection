# Incident Report: RDP Password-Guessing Attempt (Lab)

**Date:** 15 Feb 2026 · **Severity:** Medium (no compromise) · **Status:** Closed – lab exercise

## 1. Summary
On 15 Feb 2026 at 20:34 IST, Wazuh recorded 20 failed RDP logons against account `testuser` on host VICTIM-Windows (192.168.100.10), all from 192.168.100.20 (hostname `kali`) within about one second. No successful logon followed. The activity is consistent with automated password guessing (MITRE T1110.001).

## 2. Key facts
| Item | Value |
|------|-------|
| Target host | VICTIM-Windows, 192.168.100.10 |
| Target account | testuser (exists – sub-status 0xC000006A) |
| Source | 192.168.100.20, workstation name `kali` |
| Event | Windows Security 4625, logon type 3, NTLM |
| Wazuh rule | 60122 (level 5), one alert per failure |
| Volume | 20 attempts |
| Outcome | No successful logon (no 4624 from source) |

## 3. Timeline (IST)
| Time | Event |
|------|-------|
| 20:34:08 | First 4625 failure from 192.168.100.20 |
| 20:34:08 – 20:34:09 | 20 failures in total against `testuser` |
| After 20:34:09 | No 4624 success from the source observed |

## 4. Analysis
- **Automated, not human:** 20 attempts in about one second is far faster than a person can type.
- **Targeted account exists:** sub-status 0xC000006A means wrong password for a valid account, so the attacker already had a valid username.
- **Logon type 3:** with Network Level Authentication, RDP credentials are checked over the network before the session opens, so failures appear as type 3 rather than type 10.
- **Single source:** one IP and one hostname, so blocking at the source would be effective here.

## 5. Impact
No successful authentication and no evidence of access. Risk was limited to account lockout or denial of service if a lockout policy had been in place.

## 6. Response and recommendations
1. **Contain:** block 192.168.100.20 at the host firewall and network edge.
2. **Verify:** search for any 4624 from the source and any other accounts it targeted.
3. **Harden:** apply an account lockout policy, require MFA for remote access, and keep RDP off the internet (VPN or gateway only).
4. **Detect:** add a correlation rule that alerts on N or more 4625 events from one source within a short window. Add a high-severity rule for a 4624 success following that pattern.

## 7. Lessons learned
Per-event alerts alone make an analyst spot the pattern by eye. The detection should alert on the pattern itself, and the follow-up 4624 check should be part of the triage process.