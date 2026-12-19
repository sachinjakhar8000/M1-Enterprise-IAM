\# 05 — Employee Lifecycle Management



\## 1. Overview



Employee Lifecycle Management describes how employee identities and access permissions are managed throughout their employment.



The M1 IAM lab demonstrates three important processes:



1\. Employee onboarding.

2\. Department transfers.

3\. Employee offboarding.



Microsoft Entra ID, security groups, Azure RBAC and Azure CLI were used to perform these activities.



\## 2. Employee Onboarding



\### Business Scenario



A new employee joins the HR department and requires access to the organization's Azure environment.



\### Implementation



1\. Created a new employee identity in Microsoft Entra ID.

2\. Added the employee to the HR security group.

3\. Used the existing group-based RBAC assignment to provide Reader access.

4\. Tested the employee's ability to view the designated Resource Group.

5\. Attempted an unauthorized infrastructure operation to validate access restrictions.



\### Expected Result



The employee could view supported Azure resource configurations but could not create or modify infrastructure resources.



\## 3. Department Transfer



\### Business Scenario



An HR employee transfers internally to the Finance department.



\### Implementation



1\. Identified the employee's existing HR group membership.

2\. Removed the employee from the HR department group.

3\. Added the employee to the Finance department group.

4\. Reviewed the employee's access after the transfer.



\### Expected Result



The employee's department-based Azure permissions were updated through group membership changes.



This demonstrates how group-based RBAC simplifies access administration during internal transfers.



\## 4. Employee Offboarding



\### Business Scenario



An employee leaves the organization and must no longer access organizational resources.



\### Implementation



The HR User 02 test identity was selected for the offboarding exercise.



The following security activities were performed:



1\. Disabled the employee account in Microsoft Entra ID.

2\. Revoked sign-in sessions using Microsoft Graph.

3\. Checked the employee's security-enabled group memberships.

4\. Reviewed the account's disabled status.



\### Verification



The account status was confirmed as:



`accountEnabled = false`



Microsoft Graph session revocation returned:



`value = true`



The group membership query returned no security-enabled group memberships.



\### Expected Result



The employee account was disabled, refresh tokens were revoked, and no security-enabled group memberships were returned by the verification query.



\## 5. Why Employee Lifecycle Management Matters



Proper employee lifecycle management helps organizations:



\- Provide timely access to new employees.

\- Update permissions when employees change departments.

\- Reduce unauthorized access after employee departure.

\- Maintain consistent identity administration.

\- Improve security and access governance.



\## 6. Recommended Enterprise Offboarding Checklist



For a production organization, the process should also include:



\- Disable the employee account.

\- Revoke active sessions and refresh tokens.

\- Remove group memberships and application access.

\- Review direct and inherited Azure RBAC assignments.

\- Revoke credentials, tokens and other authentication methods as appropriate.

\- Transfer ownership of business data and resources.

\- Preserve records according to company retention policies.



\## 7. Conclusion



The M1 lab demonstrates practical employee onboarding, internal department transfer and offboarding procedures using Microsoft Entra ID, security groups, Azure RBAC and Microsoft Graph.

