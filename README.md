## Brute-Force Attack Detection using Wazuh SIEM in a Virtualised Environment

## Overview

This project demonstrates the detection of a brute-force attack in a controlled virtualized lab environment using Wazuh SIEM.

A simulated RDP brute-force attack was executed from an attacker machine against a Windows 11 target system. Windows security logs were collected and forwarded to a centralized Wazuh SIEM server for correlation and alert generation.

The objective was to replicate real-world enterprise authentication attack scenarios and validate log-based detection mechanisms.

---

## 1. Lab Architecture

The lab environment consists of three virtual machines deployed within an isolated internal network (192.168.100.0/24).

- **Kali Linux (Attacker)** – 192.168.100.20  
- **Windows 11 (Victim)** – 192.168.100.10  
- **Ubuntu Server + Wazuh Manager (SIEM)** – 192.168.100.5

### Architecture Diagram

![Architecture](screenshots/architecture.png)


---

### Detection Flow

1. Brute-force attack executed against RDP (Port 3389).
2. Windows Security Logs record failed login attempts.
3. Wazuh Agent forwards logs to Wazuh Manager.
4. Wazuh correlation engine detects repeated failures.
5. Alert generated in SIEM dashboard.

---

## 3. Network Configuration

### Windows IP

![Windows IP](screenshots/windows-ip.png)

### Kali IP

![Kali IP](screenshots/kali-ip.png)

### Ubuntu IP

![Ubuntu IP](screenshots/ubuntu-ip.png)

---

## 4. Wazuh Agent Status

The Windows 11 machine was configured with the Wazuh Agent and successfully registered with the Wazuh Manager.

![Agent Active](screenshots/agent-active.png)

This enabled centralized collection and analysis of Windows Security Event Logs.

---

## 5. Attack Simulation

A brute-force attack was simulated against the Windows RDP service (port 3389).

### Tool Used
- xfreerdp (Kali Linux)

### Command Used

for i in {1..20}; do xfreerdp3 /cert:ignore /v:192.168.100.10 /u:testuser /p:WrongPassword123; done


### Objective

To generate multiple failed login attempts within a short time window to simulate brute-force behavior.

### Evidence

![RDP Brute Force Execution](screenshots/rdp-bruteforce-execution.png)
---

## 6. Detection in Wazuh

Wazuh successfully detected multiple failed login attempts from the attacker machine.

### Event Details

- Event ID: 4625 (Failed Logon)
- Source IP: 192.168.100.20
- Target User: testuser
- Logon Type: 10 (Remote Interactive - RDP)
- Time Window: Multiple failures within seconds

### Log Spike (Table View)

![4625 Spike Detection](screenshots/4625-spike-detection.png)

### Detailed Log Analysis

![4625 Event Details](screenshots/4625-event-details.png)
---

## 7. MITRE ATT&CK Mapping

Technique: T1110 – Brute Force

The attacker attempted repeated authentication attempts against a remote service (RDP) to gain unauthorized access.

## 8. Incident Analysis

The activity observed matches brute-force behavior:

- Repeated authentication failures
- Same source IP
- Same target user
- High frequency within short timeframe

No successful login was observed.

This activity would trigger alerting mechanisms in a real SOC environment.
