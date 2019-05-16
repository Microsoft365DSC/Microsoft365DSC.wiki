# SPOTheme

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | The name of the theme, which appears in the theme picker UI and is also used by administrators and developers to refer to the theme in PowerShell cmdlets or calls to the SharePoint REST API. ||
| **** | Write | IsInverted | This value should be false for light themes and true for dark themes; it controls whether SharePoint uses dark or light theme colors to render text on colored backgrounds. ||
| **Palette** | Write | String | Specifies the color scheme which composes your theme. ||
| **Ensure** | Write | String | Only accepted value is 'Present'. |Present, Absent|
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||


# SPO Theme

This resource allows users to configure and monitor the themes for
their SPO tenant.

To configure your SPO themes using this configuration resource requires you to
provide a color palette which at the end defines the colors of your theme.

You can use the SPO Theme builder under:

[https://aka.ms/spthemebuilder](https://aka.ms/spthemebuilder)

to create and preview your color palette.

Once you are satisfied with the color of your theme you can copy
the JSON Output and put it directly into your configuration.

More details on the theme schema can be found
[here](https://aka.ms/AboutSPOThemes)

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
        SPOTheme MySPOTheme
        {
            GlobalAdminAccount = $credsGlobalAdmin
            CentralAdminUrl    = "https://o365spoapp-admin.sharepoint.com"
            Name               = "PSTheme1"
            IsInverted         = $false
            Palette            = '{
                "themePrimary": "#0078d4",
                "themeLighterAlt": "#eff6fc",
                "themeLighter": "#deecf9",
                "themeLight": "#c7e0f4",
                "themeTertiary": "#71afe5",
                "themeSecondary": "#2b88d8",
                "themeDarkAlt": "#106ebe",
                "themeDark": "#005a9e",
                "themeDarker": "#004578",
                "neutralLighterAlt": "#f8f8f8",
                "neutralLighter": "#f4f4f4",
                "neutralLight": "#eaeaea",
                "neutralQuaternaryAlt": "#dadada",
                "neutralQuaternary": "#d0d0d0",
                "neutralTertiaryAlt": "#c8c8c8",
                "neutralTertiary": "#c2c2c2",
                "neutralSecondary": "#858585",
                "neutralPrimaryAlt": "#4b4b4b",
                "neutralPrimary": "#333",
                "neutralDark": "#272727",
                "black": "#1d1d1d",
                "white": "#fff",
                "bodyBackground": "#0078d4",
                "bodyText": "#fff"
              }'
            Ensure             = "Present"
        }
    }
}
```

