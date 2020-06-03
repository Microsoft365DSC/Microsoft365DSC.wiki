# SPOTenantCdnEnabled

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **CdnType** | Key | String | Specifies the CDN type. The valid values are public or private. |Public, Private|
| **Enable** | Write | Boolean | Specify to enable or disable tenant CDN. ||
| **Ensure** | Write | String | Get-PNPTenantCdnEnabled always returns a value, only support value is Present |Present|
| **GlobalAdminAccount** | Write | PSCredential | Credentials of the SharePoint Admin ||

# SPOTenantCdnEnabled

### Description

This resource enables / disables SharePoint online CDN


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
        SPOTenantCdnEnabled CDN
        {
            Enable             = $True
            CdnType            = "Public"
            GlobalAdminAccount = $credsGlobalAdmin;
            Ensure             = "Present"
        }

    }
}
```

