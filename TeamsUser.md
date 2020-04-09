# TeamsUser

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **TeamName** | Key | String | Team NAme ||
| **User** | Key | String | UPN of user to add to Team ||
| **Role** | Write | String | User role in Team |Guest, Member, Owner|
| **Ensure** | Write | String | Present ensures the Team user exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to add new users to a team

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
        TeamsUser MyTeam
        {
            TeamName           = "SuperSecretTeam"
            User               = "jdoe@dsazure.com"
            Role               = "Member"
            Ensure             = "Absent"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

