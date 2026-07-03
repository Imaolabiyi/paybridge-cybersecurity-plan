# paybridge-cybersecurity-plan

> A NIST CSF-based cybersecurity plan for a simulated Nigerian fintech SMB — covering risk assessment, access control, network security, incident response, and disaster recovery, with NDPR/PCI DSS compliance mapping and a validation framework for every control.

**3MTT Cybersecurity NextGen Cohort — Capstone Project**
**Author:** Ima-obong Akinwumi Olabiyi

## Project Brief

This capstone designs, plans, and documents a comprehensive cybersecurity framework for **PayBridge Solutions Ltd.**, a simulated Lagos-based fintech SMB offering mobile money transfer, bill payments, agent banking, and micro-lending. The plan protects customer data, financial records, and payment infrastructure against ransomware, phishing, and data breaches, using a risk-based approach built on the **NIST Cybersecurity Framework** (Identify, Protect, Detect, Respond, Recover).

## Repository Structure

```
├── PayBridge_Cybersecurity_Plan.docx   # Full cybersecurity plan (main deliverable)
├── README.md                           # This file
├── docs/
│   ├── risk-register.xlsx              # Detailed risk register with treatment status
│   └── evidence/                       # Scan reports, restore-test logs, screenshots
├── policies/
│   ├── information-security-policy.md
│   ├── acceptable-use-policy.md
│   ├── incident-response-runbook.md
│   ├── data-retention-policy.md
│   └── password-mfa-standard.md
└── diagrams/
    └── network-topology.png            # Segmented network diagram (production/corporate/guest)
```

## Plan Summary

| NIST Function | Key Controls |
|---|---|
| **Identify** | Asset inventory, quarterly risk register review, DPO-owned governance |
| **Protect** | MFA + RBAC, network segmentation, WAF, TLS/AES-256 encryption, EDR + patch SLAs, security awareness training |
| **Detect** | Centralised logging, monthly **credentialed** OpenVAS/GVM scans, quarterly external scans, annual pentest, fraud/anomaly detection |
| **Respond** | NIST SP 800-61 six-phase IR plan, communication matrix, IR jump bag, NDPR 72-hour breach notification |
| **Recover** | Tiered backup strategy (RPO 15 min / RTO 4 hrs), cross-region DR, annual DR tabletop exercise |

Full detail, the risk assessment matrix, implementation roadmap, and a dedicated **Validation & Verification** section (mapping every control to how it is proven, not just documented) are in `PayBridge_Cybersecurity_Plan.docx`.

## Compliance Alignment

- **NDPR** (Nigeria Data Protection Regulation)
- **CBN Cybersecurity Framework** (licensed payment service provider requirements)
- **PCI DSS** (via tokenised card processing, no raw card data stored)

## Validation Approach

A recurring theme from earlier assessments in this program was to prove remediation, not just describe it. This plan applies that lesson throughout:

- **Credentialed vulnerability scans** (not just unauthenticated) to expose real internal software versions and patch gaps
- **Before/after scan evidence** for every closed finding
- **Backup restore testing** on a defined cadence with logged results
- **IR tabletop exercises** measuring actual time-to-containment against defined SLAs

Evidence artifacts (scan screenshots, restore logs, tabletop after-action reports) live in `docs/evidence/` as they are generated.

## Status

- [x] Risk assessment & asset inventory
- [x] Protect/Detect/Respond/Recover controls documented
- [x] Incident response plan with communication matrix and jump bag
- [x] Validation & verification section
- [ ] Evidence artifacts (scan screenshots, restore logs) — to be added as the environment is built out
- [ ] Network topology diagram export

---
*This is a simulated business created for 3MTT capstone purposes; PayBridge Solutions Ltd. is fictional.*
