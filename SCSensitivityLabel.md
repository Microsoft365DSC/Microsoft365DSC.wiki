# SCSensitivityLabel

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Key** | Write | String | Advanced settings key. ||
| **Value** | Write | StringArray[] | Advanced settings value. ||
| **localeKey** | Write | String | Name of the Local key. ||
| **Settings** | Write | InstanceArray[] | The locale settings display names. ||
| **Name** | Key | String | The Name parameter specifies the unique name for the sensitivity label. The maximum length is 64 characters. If the value contains spaces, enclose the value in quotation marks. ||
| **Ensure** | Write | String | Specify if this rule should exist or not. |Present, Absent|
| **Comment** | Write | String | The Comment parameter specifies an optional comment. ||
| **AdvancedSettings** | Write | InstanceArray[] | The AdvancedSettings parameter enables client-specific features and capabilities on the sensitivity label. The settings that you configure with this parameter only affect apps that are designed for the setting. ||
| **DisplayName** | Write | String | The DisplayName parameter specifies the display name for the sensitivity label. The display name appears in the Microsoft Office and is used by Outlook users to select the appropriate sensitivity label before they send a message. ||
| **LocaleSettings** | Write | InstanceArray[] | The LocaleSettings parameter specifies one or more localized label name or label Tooltips in different languages. Regions include all region codes supported in Office Client applications. ||
| **ParentId** | Write | String | The ParentId parameter specifies the parent label that you want this label to be under (a sublabel). You can use any value that uniquely identifies the parent sensitivity label for example name. ||
| **Priority** | Write | UInt32 | The Priority parameter specifies a priority value for the sensitivity label that determines the order of label processing. A lower integer value indicates a highter priority. ||
| **Tooltip** | Write | String | The ToolTip parameter specifies the default tooltip and sensitivity label description that's seen by users. It the value contains spaces, enclose the value in quotation marks. ||
| **Disabled** | Write | Boolean | The disabled parameter specifies whether to enable or disable the sensitivity label. ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# SCSensitivityLabel

### Description

This resource configures Sensitivity labels in Security and Compliance.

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
        SCSensitivityLabel DemoRule
        {
            Name               = "DemoLabel"
            Comment            = "Demo Label comment"
            ToolTip            = "Demo tool tip"
            DisplayName        = "Demo Label"

            LocaleSettings = @(
                MSFT_SCLabelLocaleSettings
                {
                    LocaleKey = "DisplayName"
                    Settings  = @(
                                MSFT_SCLabelSetting
                                {
                                    Key = "en-us"
                                    Value = "English Display Names"
                                }
                                MSFT_SCLabelSetting
                                {
                                    Key = "fr-fr"
                                    Value = "Nom da'ffichage francais"
                                }
                    )
                }
                MSFT_SCLabelLocaleSettings
                {
                    LocaleKey = "StopColor"
                    Settings  = @(
                                MSFT_SCLabelSetting
                                {
                                    Key = "en-us"
                                    Value = "RedGreen"
                                }
                                MSFT_SCLabelSetting
                                {
                                    Key = "fr-fr"
                                    Value = "Rouge"
                                }
                    )
                }
            )
            AdvancedSettings = @(
                MSFT_SCLabelSetting
                {
                    Key = "AllowedLevel"
                    Value = @("Sensitive", "Classified")
                }
                MSFT_SCLabelSetting
                {
                    Key = "LabelStatus"
                    Value = "Enabled"
                }
            )
            ParentId           = "Personal"
            GlobalAdminAccount = $credsGlobalAdmin
            Ensure             = "Present"
        }
    }
}
```

