# IntuneAppConfigurationPolicy

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | String | Display name of the app configuration policy. ||
| **Description** | Write | String | Description of the app configuration policy. ||
| **Ensure** | Write | String | Present ensures the policy exists, absent ensures it is removed. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Intune Admin ||


# IntuneAppConfigurationPolicy

This resource configures the Intune App configuration policies.

## Examples

### Example 1

This example creates a new App Configuration Policy.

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
        IntuneAppConfigurationPolicy AddRemoveAppConfigPolicy
        {
            DisplayName          = 'Contoso'
            Description          = 'Contoso Category'
            Ensure               = 'Present'
            GlobalAdminAccount   = $credsGlobalAdmin;
        }
    }
}
```

### Example 2

This example removes an existing App Configuration Policy.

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
        IntuneAppConfigurationPolicy DemoRemoveAppConfigPolicy
        {
            DisplayName          = 'Contoso'
            Description          = 'Contoso Category'
            Ensure               = 'Absent'
            GlobalAdminAccount   = $credsGlobalAdmin;
        }
    }
}
```

