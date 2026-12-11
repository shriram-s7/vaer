# VAER: Cyber Patrolling desk (prototype)

TN Police Hackathon 2026 entry for **Agentic AI for Cyber Patrolling & Digital Intelligence** (Cyber Crime Wing, Tamil Nadu Police).

VAER reads the daily NCRP complaint sheet, extracts cyber indicators, captures hashed evidence, collects domain, blacklist and payment intelligence, scores each website with configurable weighted red flags, and drafts Section 79(3)(b) notices only after an officer verifies the finding. On top of that it groups complaints into scam operations by Kit DNA (site fingerprints) and shared UPI payees, and watches Certificate Transparency logs for new look-alike domains.

This repository holds the clickable prototype that runs on sample data.

- `index.html` – patrol desk prototype (today's run, websites and evidence, kit families, early warning, monitoring, rules)
- `abstract.html` – project abstract

All domains, IP addresses and UPI IDs in the prototype are made-up sample data using reserved example names and documentation address ranges.

Team: S Shriram (team head), Santhosh K, Suresh R, Sidharthan H · Easwari Engineering College, Chennai
