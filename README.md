<<<<<<< HEAD
\# M1 Enterprise Identity \& Access Management (IAM)



\*\*Microsoft Azure | Microsoft Entra ID | Azure RBAC | Identity Security\*\*



\## Project Overview



This project demonstrates the design and implementation of a simulated enterprise Identity and Access Management (IAM) environment for M1 using Microsoft Azure.



The solution focuses on centralized employee identity management, department-based access control, multi-factor authentication, employee lifecycle management and Azure infrastructure security.



\## Business Problem



Organizations need a structured way to manage employee identities and control access to cloud infrastructure.



Without proper IAM controls, organizations may experience:

\- Unauthorized access to cloud resources.

\- Excessive employee permissions.

\- Inconsistent employee onboarding and offboarding.

\- Difficulty managing department-level access.

\- Security risks from inactive employee accounts.



\## Solution Architecture



The project uses Microsoft Entra ID for identity management and Azure RBAC for resource authorization.



\### Department Access Model



| Department | Security Group | Azure Role |

|---|---|---|

| IT | GRP-DEPT-IT | Contributor |

| HR | GRP-M1-HR | Reader |

| Finance | GRP-M1-FINANCE | Reader |

| Operations | GRP-M1-OPERATIONS | Reader |



All department role assignments were configured at the `rg-m1-iam-lab` Resource Group scope.



The administrative account retains its subscription-level Owner assignment.



\## Technologies Used



\- Microsoft Azure

\- Microsoft Entra ID

\- Azure Role-Based Access Control (RBAC)

\- Azure Resource Groups

\- Azure Cloud Shell

\- Azure CLI

\- Network Security Groups (NSG)

\- Microsoft Authenticator

\- Microsoft Graph API



\## Implemented Features



\### Identity Management

\- Created 9 sample employee identities.

\- Organized employees into four department security groups.

\- Managed group memberships through Microsoft Entra ID.



\### Access Management

\- Implemented group-based Azure RBAC.

\- Configured Contributor and Reader permissions.

\- Validated authorized and unauthorized operations.



\### Identity Security

\- Configured MFA for test users.

\- Disabled an employee account during offboarding.

\- Revoked sign-in sessions using Microsoft Graph.



\### Employee Lifecycle

\- Employee onboarding.

\- Department transfers.

\- Employee offboarding.



\### Network Security

\- Created and configured an NSG.

\- Added inbound HTTP and HTTPS test rules.

\- Verified that the NSG had no subnet or NIC association.



\### Security Auditing

\- Reviewed Azure RBAC assignments.

\- Checked for unexpected direct user-level assignments.

\- Validated network security configuration.

\- Verified employee offboarding operations.



\## Project Structure



```text

M1-Enterprise-IAM/

│

├── README.md

├── .gitignore

│

├── architecture/

│

├── documentation/

│   ├── 01-Project-Overview.md

│   ├── 02-User-and-Group-Management.md

│   ├── 03-Azure-RBAC-Configuration.md

│   ├── 04-MFA-and-Identity-Security.md

│   ├── 05-Employee-Lifecycle.md

│   └── 06-Security-Audit.md

│

├── screenshots/

│

└── lessons-learned/

&#x20;   └── project-learnings.md

```



\## Project Documentation



| Document | Description |

|---|---|

| Project Overview | Business scenario and objectives |

| User and Group Management | Entra ID identity administration |

| Azure RBAC Configuration | Department-based authorization |

| MFA and Identity Security | Authentication and account protection |

| Employee Lifecycle | Onboarding, transfers and offboarding |

| Security Audit | RBAC and NSG validation |



\## Security Principles Demonstrated



\- Least Privilege

\- Group-Based Access Management

\- Centralized Identity Administration

\- Multi-Factor Authentication

\- Employee Access Lifecycle Management

\- Access Validation and Auditing



\## Project Limitations



This is a simulated enterprise IAM lab with nine sample identities. It demonstrates selected Azure identity and access-management processes and is not a complete production deployment.



Advanced capabilities requiring additional Microsoft Entra licensing were not assumed to be available.



\## Learning Outcomes



Practical experience gained in:

\- Microsoft Entra ID administration.

\- Azure RBAC and role assignments.

\- Security group management.

\- Azure CLI administration.

\- Microsoft Graph session revocation.

\- Employee identity lifecycle operations.

\- Network Security Group configuration.

\- Cloud security auditing.



\## Conclusion



The M1 Enterprise IAM project demonstrates practical implementation of identity administration, role-based authorization and security validation using Microsoft Azure.



It provides a foundation for enterprise identity management and Azure Cloud Infrastructure administration.

=======
# M1-Enterprise-IAM
Enterprise Identity and Access Management using Microsoft Entra ID and Azure RBAC
>>>>>>> 172b9b7ea3dfea6c5c96b87c1c35e73c05a871df
