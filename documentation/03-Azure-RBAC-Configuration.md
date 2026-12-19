\# 03 — Azure Role-Based Access Control (RBAC)



\## 1. Overview



Azure Role-Based Access Control (RBAC) was implemented to control which employees and departments can access and manage Azure resources.



The M1 project uses group-based role assignments at Resource Group scope.



\## 2. RBAC Configuration



Resource Group: `rg-m1-iam-lab`



The following role assignments were configured:



| Security Group | Azure Role | Permission Level |

|---|---|---|

| GRP-DEPT-IT | Contributor | Manage supported Azure resources |

| GRP-M1-HR | Reader | View resource configurations |

| GRP-M1-FINANCE | Reader | View resource configurations |

| GRP-M1-OPERATIONS | Reader | View resource configurations |



The user's administrative account also has an Owner assignment inherited from subscription scope.



\## 3. Why Contributor for IT?



The IT department is responsible for infrastructure administration.



Contributor allows authorized IT group members to create, configure and manage supported Azure resources within the assigned scope.



Important limitation: Contributor does not include permission to assign Azure RBAC roles to other identities.



\## 4. Why

