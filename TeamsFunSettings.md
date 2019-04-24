# TeamsFunSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **TeamName** | Key | string | The Name of the team ||
| **AllowGiphy** | Write | string | Allow giphy in team  ||
| **GiphyContentRating** | Write | string | Giphy content rating |Strict, Moderate|
| **AllowStickersAndMemes** | Write | string | Allow stickers and mimes ||
| **AllowCustomMemes** | Write | string | Allow custom memes ||
| **Ensure** | Write | String | Placeholder only not used in resource. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to set Team fun setting on a specific Team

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
        TeamsFunSettings MyTeamFunSettings
        {
            TeamName              = "Sample3"
            AllowGiphy            = $True
            GiphyContentRating    = "strict"
            AllowStickersAndMemes = $True
            AllowCustomMemes      = $True
            GlobalAdminAccount    = $credsGlobalAdmin
            Ensure                = "Present"
        }
    }
}
```

