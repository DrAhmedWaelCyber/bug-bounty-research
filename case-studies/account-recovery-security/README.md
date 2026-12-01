# Account Recovery Security: Weak Email Change Verification

## 1. Executive Summary

This case study documents an account security weakness involving insufficient verification during a primary email address change.

The issue allowed an authenticated user to change the account's primary email address without proving control of the existing email address or completing an additional authentication challenge.

As a result, security and account recovery communications could be redirected to the newly configured email address.

## 2. Vulnerability Classification

| Attribute | Description |
|---|---|
| Category | Authentication / Account Management |
| Vulnerability Class | Insufficient Verification of Sensitive Account Changes |
| Affected Functionality | Primary Email Change |
| Authentication Required | Yes |
| Demonstrated Impact | Redirection of security and recovery communications |
| Disclosure Status | Private — Pending Disclosure Authorization |

## 3. Technical Background

Changing a primary email address is a sensitive account-management operation.

The email address may be used for:

- Account notifications.
- Security verification codes.
- Account recovery procedures.
- Identity-related communication.

Because of this, an application should verify that the person requesting the change is authorized to perform it.

A secure implementation should consider:

- Re-authentication using the current password.
- Multi-factor authentication (MFA) where available.
- Confirmation through the currently registered email address.
- Appropriate notification to the old email address.

## 4. Observed Behavior

During authorized testing, the following behavior was observed:

1. An authenticated session could initiate a primary email change.
2. Verification was performed through a code sent to the newly supplied email address.
3. The existing primary email address did not receive a confirmation request.
4. No additional password or MFA challenge was required during the tested flow.
5. Subsequent security and recovery communications were directed to the new email address.
6. Recovery-question settings could also be modified after completing the relevant verification flow.

Testing was restricted to the researcher's own test account.

No other users' accounts or data were accessed.


## 5. Attack Flow

The following diagram illustrates the behavior observed during authorized testing.

```mermaid
flowchart TD
    A["Authenticated Session"] --> B["Initiate Primary Email Change"]
    B --> C["Verification Code Sent to New Email"]
    C --> D["Confirm Email Change"]
    D --> E["Primary Email Replaced"]
    E --> F["Security Codes Redirected to New Email"]
    F --> G["Recovery Questions Modified"]

    G --> H["Recovery Channel Compromised"]

    style H fill:#f5cccc,stroke:#b33,color:#222
```

### Flow Analysis

The critical security weakness occurs during the transition from the existing primary email address to the newly supplied address.

The application verifies the replacement email but does not adequately verify authorization through the existing recovery channel or an additional authentication challenge.

As a result, subsequent security and recovery operations rely on the newly configured address.

**Testing boundary:** The flow was demonstrated using the researcher's own test account. Full password-reset takeover was not demonstrated.


## 6. Security Impact

The demonstrated behavior could allow an attacker who already possesses an authenticated session to redirect important account-security communications.

Potential consequences include:

- Loss of control over the original recovery communication channel.
- Redirection of security verification codes.
- Unauthorized modification of recovery settings.
- Increased risk of account recovery abuse.

**Important limitation:** A complete password-reset or account-takeover scenario was not demonstrated during testing. Such an outcome should not be presented as a confirmed impact.

## 7. Root Cause Analysis

The observed weakness suggests insufficient authorization controls around a sensitive account-management operation.

The application relied on verification of the newly supplied email address without adequately establishing that the authenticated user was still authorized to replace the existing primary email address.

The security boundary should protect the account's existing recovery channel, not merely verify ownership of the proposed replacement address.

## 8. Recommended Remediation

Recommended defensive controls include:

1. Require current-password verification before changing the primary email address.
2. Require MFA or an equivalent step-up authentication challenge for sensitive account changes.
3. Send a confirmation request to the currently registered email address.
4. Notify the old and new email addresses when a change is completed.
5. Apply appropriate session invalidation or re-authentication policies after sensitive changes.
6. Maintain auditable records of account recovery and email-change operations.

## 9. Responsible Disclosure

This vulnerability was reported through a private bug bounty program.

The report received a positive triage response.

Public disclosure of the affected organization, product, technical details, and reproduction steps remains subject to explicit authorization from the program.

## 10. Research Notes

This case study emphasizes an important security principle:

> Verifying ownership of a new email address is not equivalent to authorizing the replacement of an existing account recovery channel.

Sensitive account changes should require verification of the user's authority to perform the operation, not just control over the replacement destination.

---

**Disclosure:** This document is a sanitized research draft. It is not authorized for public release until the relevant program grants explicit disclosure permission.