https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/understand-ea-roles

https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/azure-billing-enterprise-agreement

https://learn.microsoft.com/en-us/entra/fundamentals/how-subscriptions-associated-directory


![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/ea246797-8c8f-4c5f-ade1-83bcd27f2038)
![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/f73917d5-1f89-48db-abe8-c8222e9d1f6f)
![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/e1e53b39-a2ee-46f5-8c08-3a942ac3de24)



Enterprise user roles
The following administrative user roles are part of your enterprise enrollment:

Enterprise administrator
EA purchaser
Department administrator
Account owner
Service administrator
Notification contact

How an Enterprise Agreement enrollment relates to Microsoft Entra ID and Azure RBAC
When your organization uses an Enterprise Agreement enrollment for Azure subscriptions, it's important to understand the various authentication and authorization boundaries and the relationship between these boundaries.

There is an inherent trust relationship between Azure subscriptions and a Microsoft Entra tenant, which is described further in [Associate or add an Azure subscription to your Microsoft Entra tenant](https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-how-subscriptions-associated-directory). An Enterprise Agreement enrollment can also use a Microsoft Entra tenant as an identity provider, depending on the [authentication level](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/ea-portal-troubleshoot#authentication-level-types) set on the enrollment and which option was selected when the enrollment account owner was created. However, apart from the account owner, Enterprise Agreement enrollment roles don't provide access to Microsoft Entra ID or the Azure subscriptions within that enrollment.

For example, a finance user is granted an Enterprise Administrator role on the Enterprise Agreement enrollment. They're a standard user without elevated permissions or roles assigned to them in Microsoft Entra ID or on any Azure management group, subscription, resource group, or resource. The finance user can only perform the roles listed at [Managing Azure Enterprise Agreement roles](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/understand-ea-roles#enterprise-administrator) and can't access the Azure subscriptions on the enrollment. The only Enterprise Agreement role with access to Azure subscriptions is the account owner because this permission was granted when the subscription was created.

Associate or add an Azure subscription to your Microsoft Entra tenant

All Azure subscriptions have a trust relationship with a Microsoft Entra tenant. Subscriptions rely on this tenant (directory) to authenticate and authorize security principals and devices. When a subscription expires, the trusted instance remains, but the security principals lose access to Azure resources. Subscriptions can only trust a single directory while one Microsoft Entra tenant may be trusted by multiple subscriptions.

When a user signs up for a Microsoft cloud service, a new Microsoft Entra tenant is created and the user is made a Global Administrator. However, when an owner of a subscription joins their subscription to an existing tenant, the owner isn't assigned to the Global Administrator role.

While users may only have a single authentication home directory, users may participate as guests in multiple directories. You can see both the home and guest directories for each user in Microsoft Entra ID.



https://learn.microsoft.com/en-us/entra/fundamentals/
![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/75b6640b-4dac-4b53-97dc-c918b0eac805)

https://learn.microsoft.com/en-us/entra/fundamentals/add-custom-domain

