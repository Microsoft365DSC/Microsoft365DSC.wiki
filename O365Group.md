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

## Examples

### Example 1

This example is used to test new resources and showcase the usage of new resources being worked on.
It is not meant to use as a production baseline.

```powershell
Configuration Example
{
    param(
        [Parameter(Mandatory = $true)]
        [PSCredential]
        $credsGlobalAdmin
    )
    Import-DscResource -ModuleName Office365DSC

    node localhost
    {
        O365Group OttawaTeam
        {
            DisplayName        = "Ottawa Employees"
            Description        = "This is only for employees of the Ottawa Office"
            GroupType          = "Office365"
            ManagedBy          = "TenantAdmin@O365DSC1.onmicrosoft.com"
            Members            = @("Bob.Houle", "John.Smith")
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

