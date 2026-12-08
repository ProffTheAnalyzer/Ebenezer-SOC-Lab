# Ebenezer SOC Lab — Hands-on Cybersecurity Portfolio

Welcome to my cybersecurity lab workspace!

This repository documents my hands-on experience working with security monitoring platforms, endpoint detection and response, threat simulations, security telemetry, and automation.

My goal is to explore how security technologies operate, understand the evidence they generate, and apply that knowledge to security investigations and incident response.

The projects include practical work with **Microsoft Sentinel, Microsoft Defender XDR/EDR, Wazuh SIEM/XDR, Windows event logging, threat detection, and SOAR automation**.

## 🛡️ Microsoft Sentinel & Defender XDR Labs

| Lab | Focus | Screenshots |
|---|---|---:|
| [Lab Setup & VM Onboarding](labs/01-vm-setup-and-onboarding/README.md) | Security lab environment and endpoint onboarding | 35 |
| [Atomic Red Team Simulation & Detection](labs/02-atomic-red-team-simulation/README.md) | Attack simulation and detection analysis | 14 |
| [Cloud Storage Phishing Analysis](labs/03-cloud-storage-phishing-analysis/README.md) | Email header and payload investigation | 15 |
| [Custom Analytic Rule & Detection](labs/04-custom-analytic-rules/README.md) | Detection logic and analytic rules | 19 |
| [Sentinel Playbooks via Logic Apps](labs/05-sentinel-logic-apps-automation/README.md) | Security orchestration and automation | 15 |
| [Conditional Access Policy Test](labs/06-conditional-access-policy/README.md) | Identity protection and access controls | 22 |
| [Microsoft Sentinel Workbooks](labs/07-sentinel-workbooks/README.md) | Security monitoring and visualization | 9 |
| [Email Policies & Threat Protection](labs/08-defender-email-threat-protection/README.md) | Email security and threat protection | 21 |

## 🔍 Wazuh SIEM/XDR Labs

| Lab | Focus | Screenshots |
|---|---|---:|
| [Ubuntu Wazuh Deployment & Windows 11 Onboarding](labs/wazuh-siem/README.md) | SIEM/XDR deployment, agents, and telemetry collection | 17 |
| [Windows Process Creation & PowerShell Logging](labs/wazuh-siem/process-creation-and-powershell-logging/README.md) | Windows Event ID 4688, PowerShell 4104, and process visibility | 9 |
| [Forwarding Wazuh Alerts to Discord](labs/wazuh-siem/discord-alert-forwarding/README.md) | Alert forwarding, Python webhook integration, and notification workflows | 24 |

## 🎯 Areas of Exploration

- **SIEM & SOC Monitoring:** Log ingestion, security alerts, correlations, and investigation.
- **EDR/XDR:** Endpoint onboarding, process activity, file events, and suspicious behavior.
- **Incident Response:** Investigating security activity, reviewing evidence, and understanding containment workflows.
- **Detection Engineering:** Developing and evaluating queries and analytic rules.
- **Threat Simulation:** Generating and examining security telemetry through controlled attack simulations.
- **Security Automation:** Playbooks, alert routing, and integrations.

## 📚 Related Projects

- [SOC Detection Engineering](https://github.com/ProffTheAnalyzer/SOC-Detection-Engineering) — KQL hunting queries, detection examples, and investigative correlations.
- [SOC Knowledge Base](https://github.com/ProffTheAnalyzer/SOC-Knowledge-Base) — Security concepts, investigative references, and SOC playbooks.

## 📝 Notes

These labs document hands-on work carried out in personal test environments. Configuration steps, platform features, and results may differ as technologies evolve.

I may revisit, improve, or expand these labs as I see fit.

---

**[Cyber Profezzor — YouTube Channel](https://www.youtube.com/@thecyberprofezzor)**

Explore my cybersecurity investigations, SOC labs, and hands-on security tutorials.
