
# STRIDE Threat Analysis - EduSecure

## 1. Introduction

STRIDE is a cybersecurity threat modeling methodology used to identify potential security threats.

This analysis focuses on protecting student accounts, administrator accounts, financial information and academic records.

## 2. STRIDE Threat Analysis

| ID | Category | Threat | Mitigation |
|---|---|---|---|
| S1 | Spoofing | Attacker uses stolen student credentials. | Strong password hashing and MFA options. |
| S2 | Spoofing | Attacker impersonates an administrator. | Mandatory administrator MFA. |
| T1 | Tampering | Student changes their fee amount. | Server-side validation. |
| T2 | Tampering | Unauthorized modification of examination marks. | Faculty permissions and audit logs. |
| T3 | Tampering | Fake payment confirmation. | Payment gateway verification. |
| R1 | Repudiation | Administrator denies changing marks. | Timestamped audit logs. |
| R2 | Repudiation | Student disputes payment. | Transaction references and receipts. |
| I1 | Information Disclosure | Student accesses another student's records. | Object-level authorization. |
| I2 | Information Disclosure | Personal information exposed in logs. | Log redaction. |
| D1 | Denial of Service | Excessive requests disrupt the portal. | Rate limiting. |
| E1 | Elevation of Privilege | Student gains administrator access. | Role-based access control. |
| E2 | Elevation of Privilege | Unauthorized financial access. | Least-privilege permissions. |

## 3. Detailed Threat Scenarios

### Threat 1: Student Account Takeover

Description:

An attacker obtains student login credentials and accesses confidential student information.

Possible impacts:
- Personal information disclosure.
- Academic information disclosure.
- Financial information disclosure.

Mitigation:
- Secure password hashing.
- Multi-factor authentication options.
- Login rate limiting.
- Secure session cookies.
- Suspicious login monitoring.

### Threat 2: Administrator Account Compromise

Description:

An attacker obtains administrator credentials and attempts to access privileged application functions.

Possible impacts:
- Unauthorized student account changes.
- Financial record manipulation.
- Examination mark modification.

Mitigation:
- Mandatory administrator MFA.
- Role-based access control.
- Secure session management.
- Privileged activity monitoring.

### Threat 3: Examination Mark Manipulation

Description:

An unauthorized person attempts to modify student internal assessment marks or examination results.

Possible impacts:
- Incorrect academic results.
- Academic disputes.
- Loss of trust in academic records.

Mitigation:
- Faculty-specific permissions.
- Approval workflow.
- Mark change history.
- Finalized result protection.
- Audit logging.

### Threat 4: Financial Record Manipulation

Description:

An attacker attempts to change semester fee balances or mark unpaid fees as paid.

Possible impacts:
- Financial losses.
- Incorrect fee balances.
- Payment disputes.

Mitigation:
- Payment gateway verification.
- Server-side fee validation.
- Transaction reconciliation.
- Duplicate notification protection.
- Financial audit records.

### Threat 5: Unauthorized Student Data Access

Description:

A student attempts to access another student's personal profile, examination marks or payment details.

Possible impacts:
- Privacy violations.
- Exposure of confidential records.

Mitigation:
- Object-level authorization.
- Student ownership validation.
- Least-privilege access.
- Security event logging.

## 4. STRIDE Security Goals

| Category | Security Goal |
|---|---|
| Spoofing | Authentication |
| Tampering | Integrity |
| Repudiation | Accountability |
| Information Disclosure | Confidentiality |
| Denial of Service | Availability |
| Elevation of Privilege | Authorization |

## 5. Conclusion

STRIDE analysis identifies security threats affecting student accounts, administrator privileges, financial transactions, examination marks and confidential information.

Implementing the recommended security controls can improve the confidentiality, integrity and availability of the EduSecure application.
