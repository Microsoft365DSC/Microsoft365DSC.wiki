# SPOStorageEntity

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Key** | Key | string | The key of the storage entity. ||
| **EntityScope** | Write | string | Scope of the storage entity. |Tenant, Site|
| **Value** | Write | string | Value of the storage entity. ||
| **Description** | Write | string | Description of storage entity. ||
| **Comment** | Write | string | Comment for the storage entity. ||
| **Ensure** | Write | string | Used to add or remove storage entity. |Present, Absent|
| **SiteUrl** | Required | string | The url of site collection or tenant. ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# SPOStorageEntity

### Description

This resource configures Storage Entity for SharePoint Online.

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
        SPOStorageEntity MyStorageEntity
        {
            Key                = "DSCKey"
            Value              = "Test storage entity"
            EntityScope        = "Tenant"
            Description        = "Description created by DSC"
            Comment            = "Comment from DSC"
            Ensure             = "Present"
            SiteUrl            = "https://o365dsc1-admin.sharepoint.com"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

