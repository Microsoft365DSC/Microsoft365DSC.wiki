# SPOPropertyBag

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Url** | Key | String | Url of the site where to configure the PropertyBag property. ||
| **Key** | Key | String | Key that should be configured. ||
| **Value** | Key | String | Value of the assigned key. ||
| **Ensure** | Write | String | Specify if this policy should exist or not. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Global Admin ||

# SPOPropertyBag

### Description

Configures a value in a site's property bag.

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
        SPOPropertyBag MyKey
        {
            Url                = "https://office365dsc.sharepoint.com/sites/Marketing"
            Key                = "MyKey"
            Value              = "MyValue"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

