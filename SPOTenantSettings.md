# SPOTenantSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **MinCompatibilityLevel** | Write | uint32 | Specifies the lower bound on the compatibility level for new sites. ||
| **MaxCompatibilityLevel** | Write | uint32 | Specifies the upper bound on the compatibility level for new sites. ||
| **SearchResolveExactEmailOrUPN** | Write | boolean | Removes the search capability from People Picker. Note, recently resolved names will still appear in the list until browser cache is cleared or expired. ||
| **OfficeClientADALDisabled** | Write | boolean | When set to true this will disable the ability to use Modern Authentication that leverages ADAL across the tenant. ||
| **LegacyAuthProtocolsEnabled** | Write | boolean | Setting this parameter prevents Office clients using non-modern authentication protocols from accessing SharePoint Online resources. ||
| **RequireAcceptingAccountMatchInvitedAccount** | Write | boolean | Ensures that an external user can only accept an external sharing invitation with an account matching the invited email address. ||
| **SignInAccelerationDomain** | Write | String | Specifies the home realm discovery value to be sent to Azure Active Directory (AAD) during the user sign-in process. ||
| **UsePersistentCookiesForExplorerView** | Write | boolean | Lets SharePoint issue a special cookie that will allow this feature to work even when Keep Me Signed In is not selected. ||
| **UserVoiceForFeedbackEnabled** | Write | boolean | Allow feedback via UserVoice. ||
| **PublicCdnEnabled** | Write | boolean | Configure PublicCDN ||
| **PublicCdnAllowedFileTypes** | Write | String | Configure filetypes allowed for PublicCDN ||
| **UseFindPeopleInPeoplePicker** | Write | boolean | When set to $true, users aren't able to share with security groups or SharePoint groups ||
| **NotificationsInSharePointEnabled** | Write | boolean | When set to $true, users aren't able to share with security groups or SharePoint groups ||
| **OwnerAnonymousNotification** | Write | boolean |  ||
| **ApplyAppEnforcedRestrictionsToAdHocRecipients** | Write | boolean |  ||
| **FilePickerExternalImageSearchEnabled** | Write | boolean |  ||
| **HideDefaultThemes** | Write | boolean | Defines if the default themes are visible or hidden ||
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||


# SPO Tenant Settings

This resource allows users to configure and monitor the tenant settings for
their SPO tenant settings.


