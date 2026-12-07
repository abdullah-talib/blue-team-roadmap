# Blue Team Roadmap

A free, hands-on path from zero to a junior **SOC analyst** or **DFIR** (digital forensics and incident response) role, with a focus on what employers in **Germany and the EU** ask for.

Every stage has its own repository with topics, free resources, labs, a portfolio project and a "done when" checklist. Work through them in order, and publish your notes and projects on GitHub as you go.

| Stage | Repository | You learn | Time (part-time) |
|---|---|---|---|
| 1 | [roadmap-01-foundations](https://github.com/abdullah-talib/roadmap-01-foundations) | Security concepts, the CIA triad, threats, Security+ level knowledge | 4 to 6 weeks |
| 2 | [roadmap-02-networking-linux](https://github.com/abdullah-talib/roadmap-02-networking-linux) | TCP/IP, DNS, HTTP, Wireshark, Linux command line, Bash, Python basics | 6 to 8 weeks |
| 3 | [roadmap-03-soc-siem](https://github.com/abdullah-talib/roadmap-03-soc-siem) | SIEM (Splunk, Sentinel, Elastic, Wazuh), log analysis, MITRE ATT&CK, Sigma | 8 to 10 weeks |
| 4 | [roadmap-04-dfir](https://github.com/abdullah-talib/roadmap-04-dfir) | Windows forensics, memory forensics, incident response, writing reports | 8 to 10 weeks |
| 5 | [roadmap-05-cloud-security](https://github.com/abdullah-talib/roadmap-05-cloud-security) | Azure and AWS basics, cloud logging, identity attacks, cloud misconfigurations | 6 to 8 weeks |

Times assume about 10 hours a week. Going faster is fine; skipping the labs is not.

## How to use this roadmap

1. **Learn, then do.** For every topic, finish at least one hands-on lab before moving on.
2. **Write it down.** Keep notes in your own GitHub repository. Explaining something in writing is the fastest way to find out what you do not understand yet.
3. **Build one portfolio project per stage.** Recruiters look for proof that you can do the work. A finished project beats ten certificates of attendance.
4. **Ask for help** in communities such as the Digital Forensics Discord server (listed on [AboutDFIR](https://aboutdfir.com)) or the subreddits r/cybersecurity and r/blueteamsec.

## Portfolio projects (examples)

These three repositories show what the stage projects can grow into:

- [detection-lab](https://github.com/abdullah-talib/detection-lab): a home SOC lab with Wazuh, Sysmon, Zeek and Atomic Red Team (stages 2 and 3)
- [sigma-rules](https://github.com/abdullah-talib/sigma-rules): detection rules in Sigma format, validated automatically on every push (stage 3)
- [dfir-writeups](https://github.com/abdullah-talib/dfir-writeups): investigation write-ups from public forensic challenges (stage 4)

## What employers in Germany ask for

Based on SOC and security analyst job ads in Germany (2025 and 2026):

| Area | What appears in job ads | Where you learn it |
|---|---|---|
| SIEM | Splunk, Microsoft Sentinel, Elastic, sometimes LogPoint or QRadar | Stage 3 |
| EDR / XDR | Microsoft Defender for Endpoint, CrowdStrike | Stage 3 |
| Query languages | KQL (Sentinel), SPL (Splunk) | Stage 3 |
| Detection | MITRE ATT&CK, Sigma, use-case development | Stage 3 |
| Incident response | Evidence collection, incident reports, escalation | Stage 4 |
| Scripting | Python, PowerShell, Bash | Stages 2 to 4 |
| Compliance | ISO 27001, BSI IT-Grundschutz, NIS2 | See below |
| Certificates often named | Microsoft SC-200, Splunk Core Power User, CompTIA Security+ | Stages 1 and 3 |
| Language | English is enough at many international companies; German is required for most public-sector and compliance roles | See below |

### Germany-specific topics

- **BSI IT-Grundschutz**: the German government's method for building an information security management system (ISMS). It is compatible with ISO 27001. The BSI publishes the [IT-Grundschutz standards, the Compendium and a free online course](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html). The English Compendium is a draft translation; only the German version counts for certification.
- **NIS2**: the EU directive that greatly expanded the number of companies that must meet cybersecurity requirements. Germany implemented it through the NIS2UmsuCG, which came into force in December 2025.
- **ISO/IEC 27001**: the international ISMS standard that many German employers expect you to understand at a basic level.
- **German language**: aim for at least A2 to B1 if you want to work in Germany. Free resources: [DW Learn German](https://learngerman.dw.com), [Goethe-Institut](https://www.goethe.de).
- **Working in Germany**: the official portal [Make it in Germany](https://www.make-it-in-germany.com) explains visas, recognition of degrees and job search.

## Certificates: which ones are worth it

Certificates open doors at the CV-screening stage, but only hands-on skills get you through the interview.

| Certificate | Level | Why |
|---|---|---|
| CompTIA Security+ | Entry | Widely recognised baseline. Free video course by [Professor Messer](https://www.professormesser.com) |
| Google Cybersecurity Certificate | Entry | Structured beginner course on [Coursera](https://grow.google/certificates/cybersecurity/) |
| Microsoft SC-200 (Security Operations Analyst) | Junior SOC | Sentinel and Defender, which many German companies use. Free [Microsoft Learn path](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/) |
| Splunk Core Certified Power User | Junior SOC | Many [free Splunk courses](https://www.splunk.com/en_us/training.html) prepare for it |
| Blue Team Level 1 (BTL1) | Junior SOC / DFIR | Practical exam, good value for blue team roles |

## Contributing

Found a dead link or a better free resource? Open an issue or a pull request. Please only suggest resources you have used yourself.

## License

[MIT](LICENSE)
