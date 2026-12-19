\# M1 Enterprise Identity \& Access Management (IAM)



\## 1. Project Overview



\*\*Project:\*\* M1 Enterprise IAM  

\*\*Platform:\*\* Microsoft Azure  

\*\*Identity Provider:\*\* Microsoft Entra ID  

\*\*Authorization:\*\* Azure Role-Based Access Control (RBAC)  

\*\*Region:\*\* Central India  

\*\*Resource Group:\*\* rg-m1-iam-lab  

\*\*Project Type:\*\* Simulated Enterprise IT Environment



\## 2. Business Scenario



M1 is a simulated enterprise organization with four departments:



\- Information Technology (IT)

\- Human Resources (HR)

\- Finance

\- Operations



The organization requires centralized employee identity management and controlled access to cloud infrastructure.



Without proper IAM implementation, an organization may face unauthorized access, excessive permissions, inconsistent employee onboarding and offboarding, and security risks from inactive accounts.



\## 3. Project Objectives



1\. Centralize employee identity management using Microsoft Entra ID.

2\. Organize employees into department-based security groups.

3\. Implement Azure RBAC for controlled resource access.

4\. Apply the principle of least privilege.

5\. Configure multi-factor authentication (MFA).

6\. Implement employee onboarding, department transfer and offboarding scenarios.

7\. Validate access permissions through Azure CLI.

8\. Review resource and network security configurations.



\## 4. Implemented Azure Environment



| Component | Configuration |

|---|---|

| Cloud Platform | Microsoft Azure |

| Identity Platform | Microsoft Entra ID |

| Resource Group | rg-m1-iam-lab |

| Region | Central India |

| Sample Employee Identities | 9 |

| Department Groups | 4 |

| IT RBAC Role | Contributor |

| HR RBAC Role | Reader |

| Finance RBAC Role | Reader |

| Operations RBAC Role | Reader |

| Network Security Group | nsg-m1-it-test-centralindia-01 |



\## 5. Security Implementation



\### Identity Management

Created sample employee identities and department-based security groups.



\### Access Management

Assigned Azure RBAC roles to security groups at Resource Group scope.



\### Authentication Security

Configured MFA using Microsoft Authenticator for test users.



\### Employee Lifecycle

Practiced employee onboarding, department transfers, account disablement and session revocation.



\### Network Security

Created an NSG with inbound HTTP and HTTPS test rules and verified that it was not associated with a subnet or network interface.



\### Security Auditing

Reviewed RBAC assignments and validated authorized and unauthorized operations.



\## 6. Expected Business Benefits



\- Centralized identity administration.

\- Consistent department-based permissions.

\- Reduced risk of excessive access.

\- Improved employee lifecycle processes.

\- Better visibility into cloud infrastructure permissions.

\- Improved security administration practices.



\## 7. Project Limitations



This is a simulated enterprise IAM lab using nine sample employee identities. It demonstrates selected identity and infrastructure access-management processes rather than a full production enterprise deployment.



Advanced Entra ID capabilities requiring additional licensing were not assumed to be available.



\## 8. Conclusion



This project demonstrates practical administration of Microsoft Entra ID, Azure RBAC, security groups, MFA, Azure CLI and Network Security Groups in a simulated enterprise environment.

