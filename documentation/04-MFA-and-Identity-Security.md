\# 04 — MFA and Identity Security



\## 1. Overview



Identity security was implemented in the M1 environment to strengthen employee account protection and reduce the risk of unauthorized access.



Microsoft Entra ID and Microsoft Authenticator were used for identity and authentication management.



\## 2. Multi-Factor Authentication (MFA)



Multi-Factor Authentication adds an additional verification step during sign-in.



Instead of relying only on a password, users must complete an additional authentication challenge.



\### Implementation

\- Configured Microsoft Authenticator for test employee accounts.

\- Completed MFA enrollment and authentication exercises.

\- Used MFA as an additional identity verification layer.



\### Security Benefits

\- Reduces the risk of compromised-password access.

\- Adds another verification factor.

\- Strengthens employee account security.

\- Helps protect access to organizational resources.



\## 3. Authentication vs Authorization



These are two different security concepts.



\### Authentication

Authentication verifies the identity of a user.



Example: An employee signs in using their credentials and completes an MFA challenge.



\### Authorization

Authorization determines what an authenticated user is permitted to access.



Example: An IT employee receives Contributor access while an HR employee receives Reader access through Azure RBAC.



\## 4. Identity Security Administration



The project included practical identity administration activities:



\- Employee account creation.

\- Security group membership management.

\- MFA configuration.

\- Account disablement during offboarding.

\- Session revocation using Microsoft Graph.



\## 5. Employee Account Protection



During the offboarding scenario, HR User 02 was disabled in Microsoft Entra ID.



The account status was verified as disabled.



The following Microsoft Graph endpoint was then used to revoke sign-in sessions:



`POST /users/{id}/revokeSignInSessions`



The operation returned a successful response.



This invalidates refresh tokens and helps prevent continued access through existing sessions. Some already-issued access tokens may remain valid until they expire.



\## 6. Security Considerations



\- MFA enrollment is not the same as enforcing MFA for every sign-in.

\- Enforcement through Conditional Access generally requires appropriate Microsoft Entra licensing.

\- Authentication methods and enrollment should be reviewed periodically.



