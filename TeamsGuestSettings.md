# TeamsGuestSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **TeamName** | Key | string | The Name of the team ||
| **AllowCreateUpdateChannels** | Write | Boolean | Allow guests to create and update channels in team. ||
| **AllowDeleteChannels** | Write | Boolean | Allow guests to delete channel in team. ||
| **Ensure** | Write | String | Placeholder only not used in resource. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# TeamsGuestSettings

### Description

This resource configures team guest settings within a Team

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
      - Description:True or false to allow team members to delete team channels

    GlobalAdminAccount
      - Required: Yes
      - Description: Credentials of the Office365 Tenant Admin

## Example

```PowerShell
        TeamsGuestSettings SetGuestMemberSettings {
            TeamName                             = 'TestTeam'
            Ensure                               = 'Present'
            AllowCreateUpdateChannels            =  $True
            AllowDeleteChannels                  =  $True
            GlobalAdminAccount                   =  $GlobalAdminAccount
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
        TeamsGuestSettings MyTeamGuestSettings
        {
            TeamName                  = "Sample3"
            AllowCreateUpdateChannels = $true
            AllowDeleteChannels       = $true
            Ensure                    = "Present"
            GlobalAdminAccount        = $credsGlobalAdmin
        }
    }
}
```

