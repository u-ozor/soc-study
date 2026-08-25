# Connections — External Labs ↔ Real Lab

This document maps TryHackMe rooms and Blue Team Labs scenarios to the siem-lab work. The point is to avoid treating external labs as separate coursework — each one should reinforce something you've already built or seen, or expose a gap worth filling.

In Obsidian with both repos in the vault, `[[siem-lab/scenarios/01-ssh-brute-force]]` links directly. If someone else has both repos cloned under the same parent, the links resolve the same way.

---

## TryHackMe SOC 1 → siem-lab

| THM Room | siem-lab touchpoint |
|---|---|
| SIEM rooms (Wazuh, Elastic) | [[siem-lab/README]] — full stack overview |
| Brute force / authentication attacks | [[siem-lab/scenarios/01-ssh-brute-force]] |
| Windows Event logs / AD attacks | [[siem-lab/scenarios/02-ad-privilege-escalation]] |
| Cloud / IAM / AWS | [[siem-lab/scenarios/03-aws-iam-enumeration]] |
| MITRE ATT&CK framework | [[siem-lab/ARCHITECTURE]] — MITRE coverage section |
| Custom detection rules | [[siem-lab/concepts-public]] — Custom Wazuh detection rules |
| Alert triage / SOC workflow | [[interview-prep/interview-prep]] — Alert Triage Categories |

*Add rows as you complete rooms.*

---

## Blue Team Labs → siem-lab

| BTL Scenario | siem-lab touchpoint |
|---|---|
| Log analysis scenarios | [[siem-lab/concepts-public]] — Windows Security Event IDs |
| Network traffic / PCAP | [[siem-lab/ROADMAP]] — Suricata (planned) |
| Phishing / email analysis | No current lab coverage — gap to note |

*Add rows as you complete labs.*

---

## Gaps this exposes

Track things the external labs cover that the homelab doesn't — these are candidates for new siem-lab scenarios or additions to the ROADMAP.

- [ ] Network traffic analysis (Suricata not yet deployed)
- [ ] DFIR / disk forensics — no current coverage
- [ ] Phishing header/email analysis — no current coverage
- [ ] Memory forensics — no current coverage
