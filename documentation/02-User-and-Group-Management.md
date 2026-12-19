\# 02 — User and Group Management



\## 1. Overview



Microsoft Entra ID was used to create and manage employee identities for the simulated M1 enterprise environment.



Employees were organized into department-based security groups to simplify identity administration and centralized access management.



\## 2. Department Structure



M1 has four departments in this lab:



| Department | Security Group | Sample Users |

|---|---|---:|

| IT | GRP-DEPT-IT | 2 |

| HR | GRP-M1-HR | 2 original users |

| Finance | GRP-M1-FINANCE | 2 original users |

| Operations | GRP-M1-OPERATIONS | 2 original users |



An additional HR test identity, HR User 02, was created for employee onboarding, department transfer and offboarding exercises.



Total sample identities created: 9.



\## 3. Security Group Design



The following Entra ID security groups were created:



\### IT Department

\*\*Group:\*\* GRP-DEPT-IT



Purpose:

\- Manage IT department access.

\- Provide controlled Azure infrastructure administration.

\- Centralize permissions for IT employees.



\### HR Department

\*\*Group:\*\* GRP-M1-HR



Purpose:

\- Organize HR employee identities.

\- Provide read-only access to the designated Azure Resource Group.



\### Finance Department

\*\*Group:\*\* GRP-M1-FINANCE



Purpose:

\- Centralize Finance employee membership.

\- Provide read-only access to the designated Azure Resource Group.



\### Operations Department

\*\*Group:\*\* GRP-M1-OPERATIONS



Purpose:

\- Centralize Operations employee membership.

\- Provide read-only access to the designated Azure Resource Group.



\## 4. Why Group-Based Access Management?



Instead of assigning Azure permissions separately to every employee, permissions were assigned to department security groups.



Benefits include:



\- Easier employee onboarding.

\- Faster department transfers.

\- Centralized permission management.

\- Reduced administrative effort.

\- Consistent access control.

\- Easier access reviews.



\## 5. Employee Onboarding



A new test employee identity, HR User 02, was created in Microsoft Entra ID and added to the HR department group.



The employee's access was tested to confirm that the assigned group permissions were effective.



\## 6. Department Transfer



HR User 02 was used to simulate an internal department transfer.



The employee was transferred from the HR department group to the Finance department group.



This demonstrated how department-based access can be updated through group membership changes.



\## 7. Identity Administration



Microsoft Entra ID and Azure CLI were used to:



\- Create employee identities.

\- Create security groups.

\- Manage group memberships.

\- Review identity information.

\- Verify employee access.



\## 8. Conclusion



The M1 identity management implementation demonstrates centralized employee identity administration and department-based group management using Microsoft Entra ID.

