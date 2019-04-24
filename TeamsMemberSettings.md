# TeamsMemberSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **TeamName** | Key | string | The Name of the team ||
| **AllowCreateUpdateChannels** | Write | Boolean | Allow members to create and update channels within team. ||
| **AllowDeleteChannels** | Write | Boolean | Allow members to delete channels within team. ||
| **AllowAddRemoveApps** | Write | Boolean | Allow members to remove apps in team. ||
| **AllowCreateUpdateRemoveTabs** | Write | Boolean | Allow members to create, update and remove tabs in team. ||
| **AllowCreateUpdateRemoveConnectors** | Write | Boolean | Allow members to create, update and remove connectors in team. ||
| **Ensure** | Write | String | Placeholder only not used in resource. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# TeamsMemberSettings

### Description

This resource configures team members settings within a Team.

## Parameters

    Ensure
      - Required: No (Defaults to 'Present')
      - Description: `Present` is the only value accepted.
          Configurations using `Ensure = 'Absent'` will throw an Error!

    TeamName
      - Required: Yes
      - Description: Name of the Team

    AllowCreateUpdateChannels
      - Required: No
      - Description: True or false to allow team members to create or update
         team channels

    AllowDeleteChannels
      - Required: No
      - Description: True or false to allow team members to delete team channels

    AllowAddRemoveApps
      - Required: No
      - Description: True or false to allow team members to add or remove
                     team apps

    AllowCreateUpdateRemoveTabs
      - Required: No
      - Description: True or false to allow team members to create, update,
                     and delete team tabs

    AllowCreateUpdateRemoveConnectors
      - Required: No
      - Description: True or false to allow team members to create, update,
                    and delete team connectors

    GlobalAdminAccount
      - Required: Yes
      - Description: Credentials of the Office365 Tenant Admin

## Example

```PowerShell
        TeamsMemberSettings SetTeamMemberSettings {
            TeamName                             = 'TestTeam'
            Ensure                               = 'Present'
            AllowCreateUpdateChannels            = $True
            AllowDeleteChannels                  = $True
            AllowAddRemoveApps                   = $True
            AllowCreateUpdateRemoveTabs          = $True
            AllowCreateUpdateRemoveConnectors    = $True
            GlobalAdminAccount                   = $GlobalAdminAccount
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
    Import-DscResource -ModuleName Office365DSC

    node localhost
    {
        TeamsMemberSettings MyTeamMemberSettings
        {
            TeamName                          = "Sample3"
            AllowCreateUpdateChannels         = $false
            AllowDeleteChannels               = $false
            AllowAddRemoveApps                = $false
            AllowCreateUpdateRemoveTabs       = $false
            AllowCreateUpdateRemoveConnectors = $false
            Ensure                            = "Present"
            GlobalAdminAccount                = $credsGlobalAdmin
        }
    }
}
```

