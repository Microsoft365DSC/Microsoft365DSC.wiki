# TeamsMessageSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **TeamName** | Key | string | The Name of the team ||
| **AllowUserEditMessages** | Write | Boolean | Allow members to edit messages within team. ||
| **AllowUserDeleteMessages** | Write | Boolean | Allow members to delete messages within team. ||
| **AllowOwnerDeleteMessages** | Write | Boolean | Allow owners to delete messages within team. ||
| **AllowTeamMentions** | Write | Boolean | Allow mentions in team. ||
| **AllowChannelMentions** | Write | Boolean | Allow channel mention in team. ||
| **Ensure** | Write | String | Placeholder only not used in resource. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# TeamsMessageSettings

### Description

This resource configures team message settings within a Team.

## Parameters

    Ensure
      - Required: No (Defaults to 'Present')
      - Description: `Present` is the only value accepted.
          Configurations using `Ensure = 'Absent'` will throw an Error!

    TeamName
      - Required: Yes
      - Description: Name of the Team

    AllowUserEditMessages
      - Required: No
      - Description: True or false to allow team members to edit messages in
         team channels

    AllowUserDeleteMessages
      - Required: No
      - Description: True or false to allow team members to delete messages
                      in team channels

    AllowOwnerDeleteMessages
      - Required: No
      - Description: True or false to allow team owner to delete messages
                     in team

    AllowTeamMentions
      - Required: No
      - Description: True or false to allow @team or @[team name] mentions.
          This will notify everyone in the team

    AllowChannelMentions
      - Required: No
      - Description: True or false Allow @channel or @[channel name] mentions.
              This will notify members who've favorited that channel

    GlobalAdminAccount
      - Required: Yes
      - Description: Credentials of the Office365 Tenant Admin

## Example

```PowerShell
        TeamsMemberSettings SetTeamMemberSettings {
            TeamName                   = 'TestTeam'
            Ensure                     = 'Present'
            AllowUserEditMessages      = $True
            AllowUserDeleteMessages    = $True
            AllowOwnerDeleteMessages   = $True
            AllowTeamMentions          = $True
            AllowChannelMentions       = $True
            GlobalAdminAccount         = $GlobalAdminAccount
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
        TeamsMessageSettings MyTeamMessageSettings
        {
            TeamName                 = "Sample3"
            AllowUserEditMessages    = $false
            AllowUserDeleteMessages  = $false
            AllowOwnerDeleteMessages = $false
            AllowTeamMentions        = $false
            AllowChannelMentions     = $false
            Ensure                   = "Present"
            GlobalAdminAccount       = $credsGlobalAdmin
        }
    }
}
```

