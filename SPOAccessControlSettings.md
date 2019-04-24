# SPOAccessControlSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **DisplayStartASiteOption** | Write | boolean | Determines whether tenant users see the Start a Site menu option ||
| **StartASiteFormUrl** | Write | string | Specifies URL of the form to load in the Start a Site dialog. The valid values are:<emptyString> (default) - Blank by default, this will also remove or clear any value that has been set.Full URL - Example: https://contoso.sharepoint.com/path/to/form ||
| **IPAddressEnforcement** | Write | boolean | Allows access from network locations that are defined by an administrator. ||
| **IPAddressAllowList** | Write | string | Configures multiple IP addresses or IP address ranges (IPv4 or IPv6). Use commas to separate multiple IP addresses or IP address ranges. ||
| **IPAddressWACTokenLifetime** | Write | uint32 | Office webapps TokenLifeTime in minutes ||
| **CommentsOnSitePagesDisabled** | Write | boolean | When this feature is set to true, comments on site pages will be disabled ||
| **SocialBarOnSitePagesDisabled** | Write | boolean | Disables or enables the Social Bar. It will give users the ability to like a page, see the number of views, likes, and comments on a page, and see the people who have liked a page. ||
| **DisallowInfectedFileDownload** | Write | boolean | Prevents the Download button from being displayed on the Virus Found warning page. ||
| **ExternalServicesEnabled** | Write | boolean | Enables external services for a tenant. External services are defined as services that are not in the Office 365 datacenters. ||
| **EmailAttestationRequired** | Write | boolean | Sets email attestation to required ||
| **EmailAttestationReAuthDays** | Write | uint32 | Sets email attestation re-auth days ||
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **Ensure** | Write | String | Only value accepted is 'Present' |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||


# SPO Access Control Settings

This resource allows users to configure and monitor the access control settings for
your SPO tenant sharing settings.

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
        SPOAccessControlSettings MyTenantAccessControlSettings
        {
            IsSingleInstance             = "Yes"
            CentralAdminUrl              = "https://o365dsc1-admin.sharepoint.com"
            GlobalAdminAccount           = $credsGlobalAdmin
            DisplayStartASiteOption      = $false
            StartASiteFormUrl            = "https://o365dsc1.sharepoint.com"
            IPAddressEnforcement         = $false
            IPAddressWACTokenLifetime    = 15
            CommentsOnSitePagesDisabled  = $false
            SocialBarOnSitePagesDisabled = $false
            DisallowInfectedFileDownload = $false
            ExternalServicesEnabled      = $true
            EmailAttestationRequired     = $false
            EmailAttestationReAuthDays   = 30
            Ensure                       = "Present"
        }
    }
}
```

