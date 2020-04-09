# SPOTenantCDNPolicy

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **CDNType** | Key | String | Type of Content Delivery Network. Can be 'Private' or 'Public'. |Private, Public|
| **ExcludeRestrictedSiteClassifications** | Write | StringArray[] | List of site classifications to exclude. ||
| **IncludeFileExtensions** | Write | StringArray[] | List of file extensions to include in the Policy. ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# SPOTenantCdnPolicy

### Description

This resource configures Content Delivery Network policies
for SharePoint Online.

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
        SPOTenantCDNPolicy PublicCDNPolicy
        {
            IncludeFileExtensions                = @('.jpg', '.png');
            GlobalAdminAccount                   = $credsGlobalAdmin
            CDNType                              = "Public";
            ExcludeRestrictedSiteClassifications = @();
        }
        SPOTenantCDNPolicy PrivateCDNPolicy
        {
            IncludeFileExtensions                = @('.gif');
            GlobalAdminAccount                   = $credsGlobalAdmin
            CDNType                              = "Private";
            ExcludeRestrictedSiteClassifications = @();
        }
    }
}
```

