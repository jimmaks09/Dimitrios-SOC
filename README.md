# Dimitrios Anastasiou

**Junior SOC Analyst — Blue Team · Threat Detection · DFIR**
Neuenhof (Aargau), Switzerland · EU citizen, B permit

Career changer: in hospitality since 2008, in security operations since 2024. I build,
document and publish my own detection and triage work so that it can be checked rather
than only claimed.

Looking for an entry-level SOC Analyst / Blue Team role in Switzerland. Comfortable with
shift, evening and weekend work in 24/7 operations.

---

## Certifications

| Certification | Issuer | Date |
|---|---|---|
| CompTIA Security+ | CompTIA | October 2026 |
| Blue Team Level 1 (BTL1) | Security Blue Team | April 2026 |
| Google IT Support | Coursera / Google | 2025 |
| TryHackMe SOC Level 1 Path | TryHackMe | August 2025 |

**Education:** BSc Computer Science, Hellenic Open University (EAP), Greece — part-time,
since October 2025, expected 2028.

---

## Projects

### AEGIS — SOC triage and threat intelligence platform
**→ [github.com/jimmaks09/Agent-Soc-Triage](https://github.com/jimmaks09/Agent-Soc-Triage)**

A local-first platform I built for alert triage, IOC enrichment and case management.

- Detection engine with ~40 rules plus 16 custom YAML hunting rules, including Sigma conversion
- Connectors for Splunk and Elastic
- Automated IOC enrichment via VirusTotal, AbuseIPDB, URLhaus, ThreatFox, MalwareBazaar and Shodan
- PCAP analysis with Scapy, MITRE ATT&CK heatmap, attack chain visualiser
- Report generation in JSON, Excel, Markdown and PDF
- Built with Python and Streamlit

### Splunk BOTS v2 — full attack chain investigation
**→ [`/BotsV2`](./BotsV2) in this repository**

Investigation of a compromised Windows host, broken into nine phases, each in its own folder:

1. Initial Reconnaissance
2. Brute Force Authentication Attack
3. Privileged Logon Confirmation
4. Post-Authentication Remote Execution
5. Lateral Movement
6. Persistence
7. Defense Evasion
8. Discovery
9. Exfiltration

[`Case-Overview.md`](./BotsV2/Case-Overview.md) summarises the case and
[`MITRE ATT&CK.md`](./BotsV2/MITRE%20ATT&CK.md) maps the observed techniques to the framework.

### Home Lab — detection engineering
Isolated Windows domain with Sysmon telemetry forwarded to Splunk. I simulate attack
techniques, analyse the resulting event traces (4624, 4625, 7045, 4104) and write my own
searches, including tuning to reduce false positives.

---

## Skills

**SIEM & detection** — Splunk, Elastic, Microsoft Sentinel, Microsoft Defender XDR, KQL,
Sigma and YAML detection rules, MITRE ATT&CK mapping, alert triage and escalation

**Forensics & network** — Volatility (memory), Autopsy (disk), Wireshark, Zeek, PCAP analysis

**Platforms & code** — Windows event logs, Sysmon, Linux / Bash, Python, SQLite

**Languages** — Greek (native), German (B2), English (B2–C1), Italian and Albanian (basic)

---

## Contact

- LinkedIn: [dimitrios-anastasiou1](https://www.linkedin.com/in/dimitrios-anastasiou1/)
- TryHackMe: [jimmaks09](https://tryhackme.com/p/jimmaks09)
