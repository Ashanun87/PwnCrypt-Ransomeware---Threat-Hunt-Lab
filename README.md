PwnCrypt — Ransomware Threat Hunt
Microsoft Defender for Endpoint | MITRE ATT&CK | KQL | Threat Hunting
Overview
PwnCrypt is an end-to-end ransomware threat hunting investigation conducted inside a Microsoft Defender for Endpoint cyber range environment. This project simulates a full ransomware attack chain and documents the complete hunt methodology from initial hypothesis through containment and remediation.
What This Project Demonstrates

Threat hunting methodology across a simulated ransomware attack chain
Advanced KQL queries targeting DeviceProcessEvents, DeviceFileEvents, and DeviceEvents tables
MITRE ATT&CK TTP mapping across 8+ techniques
Analyst-grade documentation and containment playbook

TTPs Mapped (MITRE ATT&CK)
Technique IDTechnique NameT1059.001Command and Scripting Interpreter: PowerShellT1059.003Command and Scripting Interpreter: Windows Command ShellT1486Data Encrypted for ImpactT1562.001Impair Defenses: Disable or Modify ToolsT1105Ingress Tool TransferT1005Data from Local SystemT1047Windows Management Instrumentation
Tools & Technologies

Microsoft Defender for Endpoint (MDE)
Advanced Hunting (KQL)
MITRE ATT&CK Framework
Cyber Range Lab Environment

Key Findings
Microsoft Defender successfully blocked the PwnCrypt payload at the encryption impact phase (T1486), confirmed by AntivirusDetection event for the test file. Full execution path traced from initial access through attempted data encryption using device timeline analysis.
Files in This Repository

README.md — Project overview and findings summary
hunting_queries/ — KQL queries used across each hunt phase
threat_hunt_report.md — Full analyst report with timeline, TTPs, and remediation playbook
