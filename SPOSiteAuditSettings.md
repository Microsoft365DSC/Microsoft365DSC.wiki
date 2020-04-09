# SPOSiteAuditSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Url** | Key | String | URL of the site collection to configure. ||
| **AuditFlags** | Required | String | Audit flag for the site collection. Can be 'All' or 'None'. |All, None|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||


# SPOSiteAuditSettings

Set Audit settings for a site.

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
    Import-DscResource -ModuleName Microsoft365DSC

    node localhost
    {
        SPOSiteAuditSettings MyStorageEntity
        {
            Url                = "https://contoso.sharepoint.com/sites/DemoSite"
            AuditFlags         = "All"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

