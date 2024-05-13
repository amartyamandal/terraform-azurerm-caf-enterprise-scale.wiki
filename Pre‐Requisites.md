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
https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions
https://learn.microsoft.com/en-us/entra/fundamentals/concept-learn-about-groups
![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/73a326bc-3c66-486e-bf33-a1d1d04645ad)

https://learn.microsoft.com/en-us/entra/fundamentals/five-steps-to-full-application-integration
Active Directory Federation Services
Evaluate use of AD FS for authentication with SaaS apps, line of business (LOB) apps, also Microsoft 365 and Microsoft Entra apps.
![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/7c812bb6-53c1-43b2-97f1-4cf311fb74f4)

Improve the configuration illustrated in the previous diagram by moving application authentication to Microsoft Entra ID. Enable sign-on for apps and ease application discovery with the My Apps portal.

Learn more:

[Move application authentication to Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/migrate-adfs-apps-stages)
[Sign in and start apps from the My Apps portal](https://support.microsoft.com/account-billing/sign-in-and-start-apps-from-the-my-apps-portal-2f3b1bae-0e5a-4a86-a33e-876fbd2a4510)
See the following diagram of app authentication simplified by Microsoft Entra ID.

![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/442386f5-19ff-4214-90c4-63e5fbe0cd6f)
After Microsoft Entra ID is the central IdP, you might be able to discontinue AD FS.
![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/a304f7f9-24d3-477e-85a5-9723e50dcfc1)

You can migrate apps that use a different cloud-based IdP. Your organization might have multiple Identity Access Management (IAM) solutions. Migrating to one Microsoft Entra infrastructure can reduce dependencies on IAM licenses and infrastructure costs. If you paid for Microsoft Entra ID with Microsoft 365 licenses, likely you don't have to purchase another IAM solution.

Integrate on-premises applications
Traditionally, application security enabled access during a connection to a corporate network. However, organization grant access to apps for customers, partners, and/or employees, regardless of location. Application Proxy Service in Microsoft Entra connects on-premises apps to Microsoft Entra ID and doesn't require edge servers or more infrastructure.

See: [Using Microsoft Entra application proxy to publish on-premises apps for remote users](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy)

The following diagram illustrates Application Proxy Service processing a user request.

![image](https://github.com/amartyamandal/terraform-azurerm-caf-enterprise-scale/assets/14873754/c2af1f64-6d80-49e5-ae9d-ce0680924165)
See: [Tutorial: Add an on-premises application for remote access through Application Proxy in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)

In addition, integrate application delivery controllers like F5 BIG-IP APM, or Zscaler Private Access, with Microsoft Entra ID. Benefits are modern authentication and identity management, traffic management, and security features. We call this solution secure hybrid access.

See: [Secure hybrid access: Protect legacy apps with Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/secure-hybrid-access)

For the following services, there are Microsoft Entra integration tutorials.

[Tutorial: Microsoft Entra SSO integration with Akamai](https://learn.microsoft.com/en-us/entra/identity/saas-apps/akamai-tutorial)
[Tutorial: Microsoft Entra SSO integration with Citrix ADC Security Assertion Markup Language (SAML) Connector for Microsoft Entra ID (Kerberos-based authentication)](https://learn.microsoft.com/en-us/entra/identity/saas-apps/citrix-netscaler-tutorial)
Formerly known as Citrix NetScaler
[Integrate F5 BIG-IP with Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/f5-integration)
[Tutorial: Integrate Zscaler Private Access (ZPA) with Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/saas-apps/zscalerprivateaccess-tutorial)
