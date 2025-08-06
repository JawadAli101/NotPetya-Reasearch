# NotPetya-Reasearch
This repository contains a brief research report and findings on the NotPetya cyberattack, one of the most impactful global cyber incidents in history.

📌 Overview
Name: NotPetya

Year: 2017

Type: Wiper (disguised as ransomware)

Damage: Estimated $10 billion+

🔍 Key Findings
Initial Access: Compromised software update from Ukrainian tax software M.E.Doc.

Execution: Fake CHKDSK screen and PowerShell scripts used for malware execution.

Privilege Escalation: Exploited known Windows vulnerabilities (e.g. EternalBlue).

Lateral Movement: Spread via SMBv1, PsExec, and WMI.

Credential Theft: Used Mimikatz to dump credentials from memory.

Impact: Irreversible file destruction; no real recovery possible.

Victims: Large multinational corporations (e.g., Maersk, Merck, FedEx).

💡 Lessons Learned
Patch systems promptly.

Disable outdated protocols (e.g. SMBv1).

Use network segmentation.

Maintain reliable offline backups.

Monitor for lateral movement and credential theft.


