# O365Group

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | string | The display name for the group ||
| **GroupType** | Required | string | The group's type |Office365,  Security,  DistributionList,  MailEnabledSecurity|
| **Description** | Write | string | The group's description ||
| **ManagedBy** | Write | string[] | The group's owner user principal ||
| **Members** | Write | string[] | Members of the group ||
| **Alias** | Write | string | For MailEnabledSecurity Group Types ONLY. The group's alias ||
| **PrimarySMTPAddress** | Write | string | For MailEnabledSecurity Group Types ONLY. The group's email address ||
| **Ensure** | Write | string | Present ensures the group exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to create Office 365 Users and assign them licenses.


