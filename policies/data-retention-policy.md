# Data Retention & Disposal Policy

**PayBridge Solutions Ltd.**
**Version:** 1.0 | **Effective Date:** July 2026 | **Owner:** DPO (reviewed annually)
**Related:** Cybersecurity Plan Section 4.3 (Data Protection) and Section 8 (Compliance & Regulatory Alignment)

## 1. Purpose

This policy defines how long PayBridge retains different categories of data, and how data is securely disposed of once no longer needed — balancing regulatory obligations (NDPR, CBN) against the principle of data minimisation.

## 2. Retention Schedule

| Data Category | Retention Period | Basis |
|---|---|---|
| Transaction logs (payments, transfers) | 7 years from transaction date | CBN regulatory requirement |
| Active customer KYC/account records | Duration of active account + 5 years after closure | CBN / AML requirements |
| Inactive account PII (no transactions, no login) | Purged after 5 years of inactivity | NDPR data minimisation |
| Employee HR/payroll records | 6 years after employment ends | Nigerian labour law |
| Security logs (application, firewall, CloudTrail) | 90 days hot storage, 1 year cold storage | Cybersecurity Plan Section 5.1 |
| Vulnerability scan reports & evidence | 3 years | Audit trail for compliance |
| Backup snapshots | Per Section 7.1 of the Cybersecurity Plan (35 days rolling + 7-year financial archive) | Business continuity + CBN requirement |
| Marketing/consent records | Until consent withdrawn + 2 years | NDPR accountability principle |
| Incident response records | 5 years | Post-incident audit trail |

## 3. Data Minimisation

- Only data necessary for the stated business purpose is collected at onboarding.
- Customer PII is not duplicated across systems beyond what's needed for service delivery.
- Card data is never stored directly — handled via PCI-tokenised payment gateway (see Cybersecurity Plan Section 4.3).

## 4. Secure Disposal

- **Digital records:** Cryptographic erasure (destroying encryption keys) or secure overwrite (DoD 5220.22-M standard or equivalent) before media reuse.
- **Physical records (if any):** Cross-cut shredding.
- **Decommissioned hardware:** Full disk wipe and certificate of destruction from the disposal vendor.
- Disposal actions are logged with date, method, and data category.

## 5. Data Subject Requests

Customers may request deletion of their personal data where not subject to a longer regulatory retention requirement (e.g., transaction records under CBN rules cannot be deleted early). Requests are routed to the DPO and actioned within NDPR-mandated timeframes.

## 6. Exceptions

Data subject to a legal hold (litigation, regulatory investigation, or law enforcement request) is retained beyond the standard schedule until the hold is lifted.

---
*This is a governing policy document referenced in Appendix A of the PayBridge Cybersecurity Plan. It is a simulated document created for 3MTT capstone purposes.*
