# Incident Response Runbook

**PayBridge Solutions Ltd.**
**Version:** 1.0 | **Effective Date:** July 2026 | **Owner:** IR Lead (reviewed annually + after every incident)
**Related:** Cybersecurity Plan Section 6 (Respond) — this is the standalone, usable-during-an-incident version of that section.

> Keep a printed copy of this runbook offline (per the Jump Bag inventory) — if core systems are down, you may not have access to this file.

## How to Use This Runbook

Find your situation below, follow the numbered steps in order, and use the Communication Matrix to decide who to notify and how fast.

## 1. Preparation (Before an Incident)

- IR Jump Bag is assembled and checked quarterly (see Cybersecurity Plan Section 6.1.1)
- Emergency contact list is current (legal, PR, CBN liaison, cyber insurer, DPO)
- Break-glass AWS IAM credentials are sealed and stored per company procedure
- All staff know how to report a suspected incident (Slack `#security-incidents` or `it@paybridge` email — or phone if systems are down)

## 2. Detection & Analysis

**Step 1.** Confirm the alert is real, not a false positive. Check logs in the centralised logging platform.

**Step 2.** Classify severity using this table:

| Indicator | Severity |
|---|---|
| Confirmed data breach, ransomware encryption in progress, active attacker in production | **Critical** |
| Active intrusion detected, no confirmed data loss yet | **High** |
| Isolated malware on one device, contained | **Medium** |
| Phishing email reported, policy violation, no compromise | **Low** |

**Step 3.** Notify per the Communication Matrix (Section 6.1.2 of the main plan) within the stated SLA.

**Step 4.** Start an incident log immediately: timestamp of first indicator, detection time, systems/accounts affected, actions taken so far.

**Step 5.** Where feasible, preserve volatile evidence (active network connections, memory) **before** containment actions destroy it.

## 3. Containment

**Short-term (do this first):**
- Isolate the affected host from the network (disconnect network cable / disable Wi-Fi / remove from VLAN) — do **not** power off, this preserves memory-based evidence
- Disable the compromised account(s) at the identity provider

**Long-term:**
- Rotate all potentially compromised credentials (start with privileged/admin accounts)
- Revoke active sessions and API tokens
- Apply emergency firewall rules to block the attacker's known IP/pattern

## 4. Eradication

- Identify root cause (how did the attacker get in?)
- Remove malware, backdoors, or unauthorised accounts
- **If ransomware is suspected:** rebuild the affected system from a known-good image rather than attempting to "clean" it in place
- Patch the vulnerability that enabled the incident

## 5. Recovery

- Restore from the most recent **verified clean** backup (check backup timestamp against the incident timeline — do not restore a backup that may already be compromised)
- Reconnect systems in stages, monitoring closely at each stage
- Apply heightened monitoring to affected assets for 14 days post-incident

## 6. Post-Incident Review

- Hold a formal after-action review within 5 business days
- Document: what happened, what worked, what didn't, what changes are needed
- Update the risk register and this runbook with lessons learned
- **If personal data was breached:** DPO must notify NITDA within 72 hours per NDPR

## Quick Reference — Who to Call

See the Communication Matrix in Cybersecurity Plan Section 6.1.2 for severity-based escalation paths, and the Jump Bag inventory in Section 6.1.1 for tools and offline contacts.

---
*This is a governing policy document referenced in Appendix A of the PayBridge Cybersecurity Plan. It is a simulated document created for 3MTT capstone purposes.*
