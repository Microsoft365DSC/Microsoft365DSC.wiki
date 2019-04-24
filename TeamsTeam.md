# TeamsTeam

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | string | Display Name of the Team ||
| **Group** | Write | string | Converts current O365 group to a Team, all other parameters ignore when this is passed into resource. ||
| **Description** | Write | string | Description of Team ||
| **GroupID** | Write | string | Team group ID, only used to update existing Team  ||
| **Alias** | Write | string | Alias of O365 Group associated with Team ||
| **Owner** | Write | string | Owner of the Team ||
| **Classification** | Write | string | Classification of the Team  ||
| **AccessType** | Write | String | AccessType of the Team |Public, Private|
| **Ensure** | Write | String | Present ensures the Team exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to create and update MS Teams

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
        TeamsTeam MyTeam
        {
            DisplayName        = "Sample3"
            Description        = "Sample"
            AccessType         = "Private"
            Alias              = "DSCTeam2"
            GlobalAdminAccount = $credsGlobalAdmin
            Ensure             = "Present"
        }
    }
}
```

