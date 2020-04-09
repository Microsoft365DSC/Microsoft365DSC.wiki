# SPOSiteDesignRights

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **SiteDesignTitle** | Key | String | The title of the site design ||
| **Rights** | Key | String | Rights to grant user principals on site design rights. |View, None|
| **UserPrincipals** | Write | StringArray[] | List of user principals with seperated by commas to site design rights. ||
| **Ensure** | Write | String | Used to add or remove list of users from site design rights. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# SPOSiteDesignRights

### Description

This resource configures rights on Site Designs.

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
        SPOSiteDesignRights MyTenant
        {
            SiteDesignTitle    = "Customer List"
            UserPrincipals     = "jdoe@O365DSC1.onmicrosoft.com"
            Rights             = "View"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

