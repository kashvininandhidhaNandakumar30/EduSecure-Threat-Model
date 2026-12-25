
# Risk Assessment - EduSecure

## 1. Introduction

Risk assessment is used to identify and prioritize cybersecurity risks affecting the EduSecure student management application.

The system manages student login accounts, administrator accounts, semester fee details, payment records and examination marks.

## 2. Risk Scoring Method

Risk Score = Likelihood x Impact

### Likelihood

| Value | Rating |
|---|---|
| 1 | Low |
| 2 | Medium |
| 3 | High |

### Impact

| Value | Rating |
|---|---|
| 1 | Low |
| 2 | Medium |
| 3 | High |

### Risk Classification

| Score | Risk Rating |
|---|---|
| 1-2 | Low |
| 3-4 | Medium |
| 6 | High |
| 9 | Critical |

## 3. Risk Assessment Table

The following scores are illustrative estimates.

| ID | Threat | Likelihood | Impact | Score | Rating |
|---|---|---|---|---|---|
| R1 | Student gains administrator access | 3 | 3 | 9 | Critical |
| R2 | Unauthorized examination mark modification | 3 | 3 | 9 | Critical |
| R3 | Financial record manipulation | 2 | 3 | 6 | High |
| R4 | Student information exposure | 2 | 3 | 6 | High |
| R5 | Fake payment confirmation | 2 | 3 | 6 | High |
| R6 | Administrator account takeover | 2 | 3 | 6 | High |
| R7 | Denial of service | 2 | 2 | 4 | Medium |
| R8 | Missing audit records | 2 | 2 | 4 | Medium |
| R9 | Sensitive information in logs | 1 | 3 | 3 | Medium |

## 4. Critical Risks

### Risk 1: Student Privilege Escalation

Description:

A student may attempt to access administrator functions without authorization.

Impact:
- Unauthorized student account changes.
- Exposure of confidential information.
- Unauthorized management activities.

Mitigation:
- Server-side authorization.
- Separate student and administrator roles.
- Least-privilege permissions.

### Risk 2: Examination Mark Manipulation

Description:

An unauthorized person may attempt to change examination marks.

Impact:
- Incorrect academic results.
- Academic disputes.
- Loss of trust in examination records.

Mitigation:
- Faculty-specific access.
- Approval workflow.
- Audit history.
- Finalized result protection.

## 5. High Risks

### Financial Record Manipulation

Mitigation:
- Payment gateway verification.
- Transaction validation.
- Financial record reconciliation.

### Student Information Exposure

Mitigation:
- Object-level authorization.
- Database access restrictions.
- Data minimization.

### Administrator Account Takeover

Mitigation:
- Mandatory MFA.
- Secure password storage.
- Session monitoring.

### Fake Payment Confirmation

Mitigation:
- Cryptographic payment notification verification.
- Transaction reference validation.
- Duplicate notification protection.

## 6. Medium Risks

### Denial of Service

Mitigation:
- Rate limiting.
- Availability monitoring.

### Missing Audit Records

Mitigation:
- Protected audit logging.
- Regular log reviews.

### Sensitive Information in Logs

Mitigation:
- Redact passwords and tokens.
- Restrict log access.

## 7. Risk Treatment Plan

| Threat | Security Treatment | Expected Result |
|---|---|---|
| Account takeover | MFA and secure authentication | Reduced unauthorized access |
| Marks manipulation | Approval and audit workflow | Academic integrity |
| Fee manipulation | Payment verification | Financial integrity |
| Data disclosure | Access control | Confidentiality |
| Privilege escalation | RBAC | Restricted access |
| Service disruption | Rate limiting | Improved availability |

## 8. Risk Prioritization

1. Critical risks must be addressed first.
2. High risks require strong security controls.
3. Medium risks should be monitored and mitigated.
4. Risk ratings should be reviewed after implementation and security testing.

## 9. Conclusion

The risk assessment identifies the most important cybersecurity risks affecting student and administrator accounts.

Critical risks include unauthorized administrator access and examination mark manipulation.

High risks include financial record manipulation, payment fraud and student information exposure.

Implementing the recommended controls can reduce security risks and improve the reliability of the EduSecure application.
