# IntuneDeviceCategory

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | String | Display name of the device category. ||
| **Description** | Write | String | Description of the device category. ||
| **Ensure** | Write | String | Present ensures the category exists, absent ensures it is removed. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Intune Admin ||


# IntuneDeviceCategory

This resource configures the Intune device categories.

## Examples

### Example 1

This example creates a new Device Category.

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
        IntuneDeviceCategory Demo
        {
            DisplayName          = "Contoso"
            Description          = "Contoso Category"
            Ensure               = "Present"
            GlobalAdminAccount   = $credsGlobalAdmin;
        }
    }
}
```

