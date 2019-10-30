# SPOSiteDesign

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Title** | Key | string | The title of the site design. ||
| **SiteScriptNames** | Write | string[] | The names of the site design scripts. ||
| **WebTemplate** | Write | string | Web template to which the site design is applied to when invoked. |CommunicationSite, TeamSite|
| **Description** | Write | string | Description of site design. ||
| **IsDefault** | Write | Boolean | Is site design applied by default to web templates. ||
| **PreviewImageAltText** | Write | string | Site design alternate preview image text. ||
| **PreviewImageUrl** | Write | string | Site design preview image url. ||
| **Version** | Write | uint32 | Site design version number. ||
| **Ensure** | Write | String | Used to add or remove site design. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# SPOSiteDesign

### Description

This resource configures Site Designs.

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
        SPOSiteDesign SiteDesign
        {
            Title               = "DSC Site Design"
            SiteScriptNames     = @("Cust List", "List_Views")
            WebTemplate         = "TeamSite"
            IsDefault           = $false
            Description         = "Created by DSC"
            PreviewImageAltText = "Office 365"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

