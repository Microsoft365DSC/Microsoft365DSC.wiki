# SCRetentionCompliancePolicy

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | The Name parameter specifies the unique name of the retention policy. ||
| **Ensure** | Write | String | Specify if this policy should exist or not. |Present, Absent|
| **Comment** | Write | String | The Comment parameter specifies an optional comment. ||
| **DynamicScopeLocation** | Write | String[] | Location of the dynamic scope for this policy. ||
| **Enabled** | Write | Boolean | Determines if the policy is enabled or not. ||
| **ExchangeLocation** | Write | String[] | The ExchangeLocation parameter specifies the mailboxes to include. ||
| **ExchangeLocationException** | Write | String[] | This parameter specifies the mailboxes to remove from the list of excluded mailboxes when you use the value All for the ExchangeLocation parameter ||
| **ModernGroupLocation** | Write | String[] | The ModernGroupLocation parameter specifies the Office 365 groups to include in the policy. ||
| **ModernGroupLocationException** | Write | String[] | The ModernGroupLocationException parameter specifies the Office 365 groups to exclude when you're using the value All for the ModernGroupLocation parameter. ||
| **OneDriveLocation** | Write | String[] | The OneDriveLocation parameter specifies the OneDrive for Business sites to include. You identify the site by its URL value, or you can use the value All to include all sites. ||
| **OneDriveLocationException** | Write | String[] | This parameter specifies the OneDrive for Business sites to exclude when you use the value All for the OneDriveLocation parameter. You identify the site by its URL value. ||
| **PublicFolderLocation** | Write | String[] | The PublicFolderLocation parameter specifies that you want to include all public folders in the retention policy. You use the value All for this parameter. ||
| **RestrictiveRetention** | Write | Boolean | The RestrictiveRetention parameter specifies whether Preservation Lock is enabled for the policy. ||
| **SharePointLocation** | Write | String[] | The SharePointLocation parameter specifies the SharePoint Online sites to include. You identify the site by its URL value, or you can use the value All to include all sites. ||
| **SharePointLocationException** | Write | String[] | This parameter specifies the SharePoint Online sites to exclude when you use the value All for the SharePointLocation parameter. You identify the site by its URL value. ||
| **SkypeLocation** | Write | String[] | The SkypeLocation parameter specifies the Skype for Business Online users to include in the policy. ||
| **SkypeLocationException** | Write | String[] | This parameter is reserved for internal Microsoft use. ||
| **TeamsChannelLocation** | Write | String[] | The TeamsChannelLocation parameter specifies the Teams Channel to include in the policy. ||
| **TeamsChannelLocationException** | Write | String[] | This parameter specifies the SharePoint Online sites to exclude when you use the value All for the TeamsChannelLocation parameter. You identify the site by its URL value. ||
| **TeamsChatLocation** | Write | String[] | The TeamsChatLocation parameter specifies the Teams Chat to include in the policy. ||
| **TeamsChatLocationException** | Write | String[] | This parameter specifies the SharePoint Online sites to exclude when you use the value All for the TeamsChatLocation parameter. You identify the site by its URL value. ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# SCRetentionCompliancePolicy

### Description

This resource configures a Retention Compliance Policy in Security and Compliance.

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
        SCRetentionCompliancePolicy Policy
        {
            Name               = "MyPolicy"
            Comment            = "Test Policy"
            SharePointLocation = "https://contoso.sharepoint.com/sites/demo"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

