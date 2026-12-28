# SANS Internet Storm Center (ISC) Internship Portfolio

Threat intelligence research, cloud honeypot engineering, and real-world attack analysis completed during my internship with the **SANS Internet Storm Center (ISC)**.

Over a 16-week period, I deployed and hardened a cloud-hosted **DShield honeypot** on Microsoft Azure, monitored live internet-facing traffic, and translated **1.75 million+ connection attempts** (635,860 SSH; 1,121,780 HTTP) into actionable defensive guidance, IOCs, and MITRE ATT&CK mappings.

## Key Metrics
* **1.75M+** Combined SSH & HTTP Connection Attempts Analyzed
* **168** Source Countries Observed
* **8** Published Guides & Threat-Research Reports

## Published Reports & Guides

| # | Type | Title | Summary | Link |
|---|---|---|---|---|
| 01 | Deployment Guide | **Deploying & Hardening a DShield Honeypot on Microsoft Azure** | Step-by-step guide to provisioning an Ubuntu VM in Azure, configuring NSG and Application Security Group rules, isolating SSH management on port 12222 with ed25519 keys, and standing up a SANS ISC DShield sensor. | [View PDF](./reports/01-dshield-azure-deployment-guide.pdf) |
| 02 | Blog Post | **Inside the DShield Honeypot: Turning Raw Attack Logs into Better Security** | Walkthrough of investigating Cowrie SSH honeypot logs with `jq` and `hassh` fingerprinting to uncover a Mirai botnet campaign (`bins.sh` dropper)—paired with practical defensive controls. | [View PDF](./reports/02-inside-the-dshield-honeypot-blog.pdf) |
| AO2 | Attack Observation | **Dissecting a Password-Spray C2 Campaign** | Analyzed a root-account SSH password-spray compromise that staged a command-and-control (`bot`) payload via a single chained command. Mapped to MITRE ATT&CK with IOCs and SSH hardening recommendations. | [View PDF](./reports/ao2-password-spray-c2.pdf) |
| AO3 | Attack Observation | **Tracking Mirai Across 78 IPs with SSH Fingerprinting** | Used SSH `hassh` fingerprinting to pivot from one malicious IP to a 78-IP Mirai botnet campaign (51 root logins, 320 guessed passwords) delivering the `bins.sh` dropper. | [View PDF](./reports/ao3-mirai-78-ips-hassh.pdf) |
| AO4 | Attack Observation | **How Attackers Turn Exposed SSH Into a Mining Rig** | Investigated a distributed brute-force campaign spanning 488 IPs that deployed Bashlite malware, modified `.bashrc` for persistence, and installed the Redtail Monero coin miner. | [View PDF](./reports/ao4-bashlite-redtail-miner.pdf) |
| AO5 | Attack Observation | **1.75 Million Connection Attempts: What 14 Weeks of Honeypot Data Reveals** | Executive wrap-up of 3.5 months of live sensor data—635,860 SSH attempts and 1,121,780 HTTP requests across 168 countries—highlighting top credentials, CVEs, and defensive priorities. | [View PDF](./reports/ao5-1-75m-telemetry-wrapup.pdf) |
| AO6 | Attack Observation | **Cloud Compute Services Become a Miner** | Documented Outlaw Hacking Group tactics targeting exposed SSH services to inject `authorized_keys` backdoors, reset user passwords, and deploy a Monero miner (MITRE T1496). | [View PDF](./reports/ao6-outlaw-hacking-group.pdf) |
| AO7 | Attack Observation | **Forged Cookies to Proxied Traffic: Inside a Stealth SSH-to-IMAP Proxy Campaign** | Examined automated RouterSploit-style probing and forged web cookies that pivoted into Cowrie SSH to proxy TCP traffic over IMAP—showing how attackers repurpose systems as relays. | [View PDF](./reports/ao7-ssh-to-imap-proxying.pdf) |
