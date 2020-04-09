# SPOUserProfileProperty

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Key** | Write | String | Name of the User Profile Property. ||
| **Value** | Write | String | Value of the User Profile Property. ||
| **UserName** | Key | String | Username of the user to configure the profile properties for. E.g. John.Smith@contoso.com ||
| **Properties** | Write | InstanceArray[] | Array of MSFT_SPOUserProfilePropertyInstance representing the profile properties to set. ||
| **Ensure** | Write | String | Only accepted value is 'Present'. |Present|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Global Admin. ||


# SPOUserProfileProperty

This resource allows users to configure and monitor the profile
properties of a user.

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
        SPOUserProfileProperty AdminFavoriteColor
        {
            UserName           = "John.Smith@contoso.com"
            Properties         = @(
                MSFT_SPOUserProfilePropertyInstance
                {
                    Key   = "MyProperty"
                    Value = "MyValue"
                }
            )
            GlobalAdminAccount = $credsGlobalAdmin
            Ensure             = "Present"
        }
    }
}
```

