\# 06 — Security Audit and Validation



\## 1. Overview



A security audit was performed on the M1 Enterprise IAM lab to validate identity access, Azure RBAC assignments and Network Security Group configuration.



The objective was to verify that department permissions followed the principle of least privilege.



\## 2. RBAC Security Audit



The following Azure role assignments were verified at Resource Group scope.



| Security Group | Assigned Role | Audit Result |

|---|---|---|

| GRP-DEPT-IT | Contributor | Verified |

| GRP-M1-HR | Reader | Verified |

| GRP-M1-FINANCE | Reader | Verified |

| GRP-M1-OPERATIONS | Reader | Verified |



The administrative account retained its expected subscription-level Owner assignment.



No additional direct user-level assignments were returned by the resource-group user assignment query.



\## 3. Access Validation



Azure CLI was used to test actual permissions.



\### Successful Operations

\- IT User 01 successfully created an NSG security rule.

\- HR User 01 successfully viewed the designated Resource Group.



\### Restricted Operations

\- HR User 01 received AuthorizationFailed when attempting an NSG security rule operation.

\- Finance User 01 received AuthorizationFailed during infrastructure modification testing.

\- Operations user testing was blocked during an unauthorized NSG operation.

\- IT User 01 could not create Azure RBAC role assignments using Contributor permissions.



These tests confirmed the expected separation between read-only access, resource management and role assignment permissions.



\## 4. Network Security Group Audit



\*\*NSG Name:\*\* nsg-m1-it-test-centralindia-01



The NSG contained the following inbound test rules:



| Rule Name | Priority | Protocol | Port | Action |

|---|---:|---|---:|---|

| Allow-HTTP-Test | 200 | TCP | 80 | Allow |

| Allow-HTTPS-Test | 210 | TCP | 443 | Allow |



\### Association Verification



The NSG provisioning state was confirmed as:



`Succeeded`



Subnet association: None



Network interface association: None



The NSG was not attached to a live subnet or network interface. Therefore, its rules were not affecting live network traffic.



\## 5. Identity Security Audit



The following identity security activities were completed:



\- MFA configuration for test users.

\- Employee account disablement.

\- Microsoft Graph session revocation.

\- Security-enabled group membership verification.



\### Offboarding Verification



HR User 02 was disabled successfully.



Microsoft Graph session revocation returned a successful response.



The group membership verification query returned no security-enabled group memberships.



\## 6. Security Findings



| Security Area | Finding |

|---|---|

| Department-based RBAC | Configured and verified |

| Least-privilege permissions | Demonstrated |

| Direct user-level RBAC | No additional assignments returned by the audit query |

| MFA | Configured for test users |

| Employee offboarding | Account disabled and sessions revoked |

| NSG configuration | Two inbound test rules verified |

| NSG association | No subnet or NIC association |



\## 7. Recommendations



For a production deployment, the following improvements should be considered:



1\. Review Azure RBAC assignments periodically.

2\. Enforce MFA using an appropriate licensed security policy.

3\. Review privileged accounts and administrative permissions.

4\. Remove unnecessary network access rules.

5\. Implement recurring employee access reviews.

6\. Monitor identity and resource activity logs.

7\. Establish documented onboarding and offboarding procedures.



\## 8. Audit Conclusion



The M1 Enterprise IAM lab successfully demonstrated department-based access control, identity lifecycle management, authentication security and infrastructure permission validation using Microsoft Azure services.



The implementation provides a foundation for understanding enterprise identity administration and Azure access governance.

