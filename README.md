# VENOM_SIEM_SIMULATOR

VENOM — Vigilant Engine for Network & Operations Monitoring .
Here's what's packed inside:
14 Detection Rules (SIGMA-style):
SSH Brute Force, RDP Lateral Movement, Port Scan, PowerShell Encoded Commands, DNS Tunneling, FTP Exfiltration, LSASS Dump, DLL Injection, New Admin Account, SQLi, AV/EDR Disabled, Phishing Click, Obfuscated Script, Wget/Curl Download
5 Live Charts:

Donut — Severity distribution (Critical/High/Medium/Low)
Line — Alerts over time in rolling 15-min buckets
Horizontal Bar — Top attack techniques by hit count
Source IP Bar — Top offending IPs
Category Pie — Alert category breakdown

MITRE ATT&CK View:
Every alert maps to a real TTP (T1110, T1059, T1046…) with tactic, technique name, and hit count cards — plus a bar chart showing technique frequency.
Incident Detail Panel:
Click any alert row → slide-in panel shows raw log, MITRE context, recommended SOC response actions, and status update (New → Investigating → Acknowledged).
Other features:

Live log stream with pause/resume
Toggle individual rules on/off
Sensor status sidebar (5 simulated sensors)
Toast notifications for incoming alerts
Auto-ingest every 8 seconds + manual ingest button
Scanline CRT overlay + full hacker aesthetic with Orbitron + Share Tech Mono fonts
