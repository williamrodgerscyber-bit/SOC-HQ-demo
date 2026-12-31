# SOC-HQ — Personal SOC Learning Workbench

![SOC-HQ future vision: multi-tier SOC learning workbench and lab](assets/soc-hq-future-vision.svg)

*Future vision when complete — not a claim that every tier/mode below is built today. Current status is labelled honestly in this README.*

**Live demo:** https://williamrodgerscyber-bit.github.io/SOC-HQ-demo/

## Why I am building this

I am building SOC-HQ to learn Tier 1 SOC analyst work beside a real private Splunk home lab: read an alert, write a ticket, investigate in Splunk, rule out benign explanations, choose a defensible disposition, and write the result clearly.

This is a personal learning workbench. It is **not a commercial SIEM**, not a fake enterprise SOC, and not a replacement for Splunk. The public demo is read-only and uses preset training data only — no live lab, backend, internal logs, hostnames, IPs, tokens, or credentials are exposed.

## Current focus: Manual Blue Team

Current work is the Tier 1 blue-team workflow:

**Brief → Alert → Ticket → Investigation → Disposition → Debrief**

Evidence rules:

- Cases in the private setup start from real fired Splunk alerts read back through the Splunk REST API; the webhook is notification-only with six fields and never creates a fake case by itself.
- Record evidence in my own words with provenance: index, sourcetype, time window, exact query, and what the evidence does not prove.
- Require at least two independent sources, or mark the case **Undetermined** and name the missing source.
- Address the benign-twin explanation before calling activity malicious.
- End with exactly one of five dispositions: Undetermined; True Positive - Suspicious Activity; Benign Positive - Suspicious But Expected; False Positive - Incorrect Analytic Logic; False Positive - Inaccurate Data.
- No XP, levels, score, pass/fail, or automatic verdict. SOC-HQ checks completeness; I make the decision.

First proof case focus: **Password Spraying (MITRE ATT&CK T1110.003)** — separating broad low-count authentication failures from normal admin/service activity.

## Complete idea: why each mode exists

| Mode | Status | Why it exists |
|---|---|---|
| Manual Blue | Now | Learn alert triage, Splunk investigation, evidence, ticketing, disposition, and escalation on real fired alerts. |
| Manual Red | Later | Run approved techniques by hand in my isolated lab to create real telemetry and understand what attacker actions look like in logs. |
| Automated Red | Later | Repeat approved lab tests safely and consistently, with audit records, cleanup, and a kill switch, so detections can be regression-tested. |
| Manual Purple | Later | Put attack and defense together: state expected telemetry, run the technique, check Logged / Alerted / Triaged, find the gap, fix it, and retest. |
| Automated Purple | Later | Schedule validation and track coverage gaps over time, while I still investigate and choose every disposition manually. |
| Bug Bounty | Later, after the website is going | Practice authorized, in-scope web testing and reporting only after the SOC foundation is solid. |
| Wireshark / PCAP | Later, Tier 2 investigation pivot | Pivot from a Splunk alert/case to packet evidence and back: confirm protocols, sessions, payload indicators, and what packets do not prove. Tier 1 learns when to escalate/request PCAP; Tier 2 uses it in investigation; Tier 3 uses deeper protocol/forensic analysis. |
| Detection Engineering | Later | Turn proven investigations into tested, tuned detections after Tier 1/2/3 analyst foundations. |
| Python / Automation | Later | Automate repetitive analyst work after I can do the procedure manually and explain it. |

Red and purple modes are lab-only and approval-gated. They exist to improve detection and investigation, not to attack real systems.

## Architecture

```mermaid
flowchart LR
    Lab["Private home lab<br/>Windows logs + Sysmon"] --> Splunk["Splunk Enterprise<br/>private"]
    Splunk --> Alert["Real fired alert"]
    Alert --> Webhook["Webhook<br/>notification only · 6 fields"]
    Alert --> REST["Splunk REST API<br/>alert readback"]
    Webhook --> HQ["SOC-HQ<br/>Brief → Alert → Ticket → Investigation → Disposition → Debrief"]
    REST --> HQ
    HQ --> Evidence["Evidence record<br/>2+ sources · benign twin · exact 5 dispositions"]
    Evidence -.-> Demo["Public demo<br/>preset training data only"]
```

## Demo status

- **Available in public demo:** read-only Mission Control / Shift Mode entry, SOC Analyst and Detection Engineering workspace shells, Situation Room layout, Knowledge Center / cheat-sheet library structure, preset training data.
- **Outline / reference structure:** maps, Event ID libraries, MITRE ATT&CK / Attack Catalog, SPL reference, telemetry and runbook structure where labelled.
- **Planned / not implemented:** complete local case loop on live lab alerts, manual/automated red, manual/automated purple, bug bounty, detection-engineering workshop, Python automation, sanitized portfolio case summaries.

Status labels in the demo govern. A screen being visible does not mean the live-lab workflow behind it is finished.

## Skills this project is meant to prove

- Splunk search and alert investigation
- Windows Security logs and Sysmon telemetry
- Wireshark / PCAP pivot at Tier 2 investigation level
- MITRE ATT&CK mapping
- Evidence-based triage and benign-explanation rule-out
- Ticket writing, escalation, and clear 5Ws handoff
- Honest status, privacy boundaries, and sanitized public reporting

## Target role

Target path: Tier 1 SOC Analyst → Tier 2/3 → Detection Engineering → advanced security/automation engineering. This project is the long-term workbench I am building to practice that path with proof, not claims.

## Repository boundary

- Private `SOC-HQ` repository is the source of truth for the real app.
- This public `SOC-HQ-demo` repository holds the read-only demo and this README.
- Demo data is preset/training-safe. Private lab material, secrets, and unsanitized cases stay out of this repository.
