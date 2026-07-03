# Password & MFA Standard

**PayBridge Solutions Ltd.**
**Version:** 1.0 | **Effective Date:** July 2026 | **Owner:** IT Admin (reviewed annually)
**Related:** Cybersecurity Plan Section 4.1 (Identity & Access Management)

## 1. Purpose

This standard defines minimum requirements for passwords and multi-factor authentication (MFA) across all PayBridge accounts and systems, to reduce the risk of credential compromise (Risk R-06 in the Risk Register).

## 2. Password Requirements

| Requirement | Standard |
|---|---|
| Minimum length | 12 characters |
| Complexity | Mix of uppercase, lowercase, numbers, and symbols |
| Rotation | Every 90 days for privileged/admin accounts; standard accounts rotate on suspected compromise only (per current best practice, forced frequent rotation for all users is not required) |
| Reuse | Cannot reuse last 5 passwords |
| Storage | Must be stored in the company-approved password manager — never in plaintext files, spreadsheets, or sticky notes |
| Shared/generic logins | Prohibited. Every account must map to a named individual |

## 3. Multi-Factor Authentication (MFA)

MFA is **mandatory** for:

- Admin console access (application backend)
- AWS root account and all IAM users
- Corporate email (Microsoft 365)
- VPN access
- Password manager master account

**Accepted MFA methods (in order of preference):** hardware security key > authenticator app (TOTP) > SMS (fallback only, not for privileged accounts).

## 4. Privileged Access

- Privileged/admin credentials are vaulted and checked out per use, not held indefinitely by individuals.
- Privileged accounts require MFA with an authenticator app or hardware key — SMS is not accepted for privileged accounts.
- Break-glass emergency access credentials are sealed, logged, and only used per the Incident Response Runbook.

## 5. Troubleshooting & Support

| Issue | Action |
|---|---|
| Locked out after failed MFA attempts | Contact IT Admin via phone (not email) for identity verification and reset |
| Lost or stolen device with MFA app/authenticator | Report to IT Admin **immediately** — device is revoked from all accounts within 1 hour |
| New device setup | IT Admin re-enrols MFA after verifying identity via a secondary channel (video call or in-person) |
| Forgotten password | Self-service reset via the password manager; no password is ever reset by IT reading it aloud or sending it by email |

## 6. Lost Device / Revocation Procedure

1. Employee reports loss to IT Admin immediately (phone/Slack from any device).
2. IT Admin revokes the device from MDM, forces logout of all active sessions tied to that device, and disables associated MFA registrations.
3. If the device had access to Production systems, rotate any credentials cached or auto-filled on that device.
4. Log the incident; if customer data may have been exposed, escalate per the Incident Response Runbook.

## 7. Estimated Time for Common Actions

| Action | Typical time |
|---|---|
| New account MFA enrolment | 10 minutes |
| Password reset via self-service | 5 minutes |
| Lost device revocation (Section 6) | 15–30 minutes |
| Privileged credential checkout from vault | 2 minutes |

---
*This is a governing policy document referenced in Appendix A of the PayBridge Cybersecurity Plan. It is a simulated document created for 3MTT capstone purposes.*
