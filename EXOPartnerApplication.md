# EXOPartnerApplication

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | The Name parameter specifies a new name for the partner application. ||
| **ApplicationIdentifier** | Write | String | The ApplicationIdentifier parameter specifies a unique application identifier for the partner application that uses an authorization server. ||
| **AcceptSecurityIdentifierInformation** | Write | Boolean | The AcceptSecurityIdentifierInformation parameter specifies whether Exchange should accept security identifiers (SIDs) from another trusted Active Directory forest for the partner application. ||
| **AccountType** | Write | String | The AccountType parameter specifies the type of Microsoft account that's required for the partner application. |OrganizationalAccount, ConsumerAccount|
| **Enabled** | Write | Boolean | The Enabled parameter specifies whether the partner application is enabled. ||
| **LinkedAccount** | Write | String | The LinkedAccount parameter specifies a linked Active Directory user account for the application. ||
| **Ensure** | Write | String | Specify if the Partner Application should exist or not. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# EXOPartnerApplication

### Description

This resource configures Partner Applications in Exchange Online.


