# O365OrgCustomizationSetting

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **Ensure** | Write | String | Since there is only one setting availble, this must be set to 'Present' |Present|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin. ||

# O365OrgCustomizationSetting

### Description

This resource configures the tenant settings so that the tenant runs in a fully
configurable mode. Usually tenants are created in a mode, that limits options to
customize the tenant. This setting is reflected by the Organization Config proptery
`IsDehydrated: True`.
Running this resource will set the property to false.

Currently there is no setting available to undo Enable-OrganizationCustomization.

## Parameters

IsSingleInstance

- Required: Yes
- Description: Single instance resource, the value must be 'Yes'

Ensure

- Required: No (Defaults to 'Present')
- Description: `Present` is the only value accepted.
  Configurations using `Ensure = 'Absent'` will throw an Error!

GlobalAdminAccount

- Required: Yes
- Description: Credentials of the Office 365 Global Admin

## Example

```PowerShell
        O365OrgCustomizationSettting EnableOgranizationCustomization {
            IsSingleInstance    = 'Yes'
            Ensure              = 'Present'
            GlobalAdminAccount  = $GlobalAdminAccount
        }
```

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
        O365OrgCustomizationSetting O365OrgCustomizationSetting
        {
            IsSingleInstance   = "Yes"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

