# Phishing Email Analysis

## Overview
This project analyzes a phishing email to extract indicators of compromise (IOCs), review suspicious links/attachments, and document the investigation process.

## Tools & Technologies
- Thunderbird / Outlook
- Online sandbox (VirusTotal, Hybrid Analysis)
- Header analysis tools
- Wireshark (for attachment traffic analysis)

## Key Steps
1. Collected a phishing email sample (simulated).
2. Analyzed headers for spoofed sender domains.
3. Extracted and sandboxed malicious attachment.
4. Documented indicators (URLs, hashes, IPs).

## Results
- Identified spoofed domain: `micros0ft-support.com`.
- Extracted malicious executable with SHA256 hash.
- Sandbox confirmed keylogger behavior.

## Screenshots
![Email Header](screenshots/header_analysis.png)  
![VirusTotal](screenshots/virustotal_report.png)

## What I Learned
- How SOC analysts handle suspected phishing attempts.
- Importance of verifying email headers and domains.
- How to safely analyze malware artifacts in a sandbox.
