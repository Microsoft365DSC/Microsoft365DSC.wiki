# SPOSite

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Url** | Key | string | The URL of the site collection ||
| **Owner** | Key | string | The username of the site collection administrator ||
| **StorageQuota** | Write | uint32 | The resource quota to apply to the site collection. Default value is 26214400 ||
| **Title** | Write | string | The title of the site ||
| **CompatibilityLevel** | Write | uint32 | The compatibility level of the site ||
| **LocaleId** | Write | uint32 | The locale code of the site ||
| **ResourceQuota** | Write | uint32 | The resource quota to apply to the site collection ||
| **Template** | Write | string | The template to apply to the site collection ||
| **TimeZoneId** | Write | uint32 | Id ot the Timezone to assign to this site collection ||
| **AllowSelfServiceUpgrade** | Write | boolean | Determines whether site collection administrators can upgrade their site collections. ||
| **DenyAddAndCustomizePages** | Write | boolean | Determines whether the Add And Customize Pages right is denied on the site collection. For more information about permission levels, see User permissions and permission levels in SharePoint. ||
| **LockState** | Write | string | Sets the lock state on a site. Valid values are: NoAccess and Unlock. When the lock state of a site is NoAccess, all traffic to the site will be blocked. |NoAccess, Unlock|
| **ResourceQuotaWarningLevel** | Write | uint32 | Specifies the warning level in megabytes of the site collection to warn the site collection administrator that the site is approaching the resource quota. ||
| **SharingCapability** | Write | string | Determines what level of sharing is available for the site. The possible values are: Disabled - don't allow sharing outside your organization, ExistingExternalUserSharingOnly - Allow sharing only with the external users that already exist in your organization's directory, ExternalUserSharingOnly - allow external users who accept sharing invitations and sign in as authenticated users, or ExternalUserAndGuestSharing - allow sharing with all external users, and by using anonymous access links. |Disabled, ExistingExternalUserSharingOnly, ExternalUserSharingOnly, ExternalUserAndGuestSharing|
| **StorageQuotaWarningLevel** | Write | uint32 | Specifies the warning level in megabytes of the site collection to warn the site collection administrator that the site is approaching the storage quota. ||
| **CommentsOnSitePagesDisabled** | Write | boolean | Configure comments on site pages ||
| **SocialBarOnSitePagesDisabled** | Write | boolean | Disables or enables the Social Bar for Site Collection. ||
| **DisableAppViews** | Write | string | Disables or enables AppViews. |Unknown, Disabled,  NotDisabled|
| **DisableCompanyWideSharingLinks** | Write | string | Disables or enables company wide sharing links. |Unknown, Disabled,  NotDisabled|
| **DisableFlows** | Write | string | Disables or enables Flows. |Unknown, Disabled,  NotDisabled|
| **RestrictedToGeo** | Write | string | Defines geo-restriction settings for this site |NoRestriction,  BlockMoveOnly,  BlockFull,  Unknown|
| **SharingAllowedDomainList** | Write | string | Specifies a list of email domains that is allowed for sharing with the external collaborators. Use the space character as the delimiter. ||
| **SharingBlockedDomainList** | Write | string | Specifies a list of email domains that is blocked for sharing with the external collaborators. ||
| **SharingDomainRestrictionMode** | Write | string | Specifies the external sharing mode for domains. |None, AllowList,  BlockList|
| **ShowPeoplePickerSuggestionsForGuestUsers** | Write | boolean | To enable the option to search for existing guest users at Site Collection Level, set this parameter to $true. ||
| **DefaultSharingLinkType** | Write | string | None - Respect the organization default sharing link type AnonymousAccess - Sets the default sharing link for this site to an Anonymous Access or Anyone link Internal - Sets the default sharing link for this site to the organization link or company shareable link Direct - Sets the default sharing link for this site to the Specific people link |None, AnonymousAccess,  Internal, Direct|
| **DefaultLinkPermission** | Write | string | The default link permission for the site collection |None, View,  Edit|
| **HubUrl** | Write | string | The URL of the Hub site the site collection needs to get connected to ||
| **AnonymousLinkExpirationInDays** | Write | uint32 | Specifies that all anonymous/anyone links that have been created (or will be created) will expire after the set number of days. Only applies if OverrideTenantAnonymousLinkExpirationPolicy is set to true. To remove the expiration requirement, set the value to zero (0) ||
| **OverrideTenantAnonymousLinkExpirationPolicy** | Write | boolean | False - Respect the organization-level policy for anonymous or anyone link expiration. True - Override the organization-level policy for anonymous or anyone link expiration (can be more or less restrictive) ||
| **Ensure** | Write | string | Present ensures the site collection exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to create and monitor SharePoint Online Site Collections.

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
        SPOSite ee4a977d-4d7d-4968-9238-2a1702aa699c
        {
            Url                                         = "https://office365dsc.sharepoint.com/sites/testsite1"
            StorageQuota                                = 26214400
            LocaleId                                    = 1033
            Template                                    = "STS#3"
            GlobalAdminAccount                          = $credsGlobalAdmin
            Owner                                       = "admin@Office365DSC.onmicrosoft.com"
            CompatibilityLevel                          = 15
            Title                                       = "TestSite"
            Ensure                                      = "Present"
            DenyAddAndCustomizePages                    = $false
            StorageQuotaWarningLevel                    = 25574400
            LockState                                   = "Unlock"
            SharingCapability                           = "Disabled"
            CommentsOnSitePagesDisabled                 = $false
            SocialBarOnSitePagesDisabled                = $false
            DisableAppViews                             = "NotDisabled"
            DisableCompanyWideSharingLinks              = "NotDisabled"
            DisableFlows                                = "NotDisabled"
            RestrictedToGeo                             = "BlockMoveOnly"
            SharingDomainRestrictionMode                = "None"
            SharingAllowedDomainList                    = ""
            SharingBlockedDomainList                    = ""
            ShowPeoplePickerSuggestionsForGuestUsers    = $false
            DefaultSharingLinkType                      = "None"
            DefaultLinkPermission                       = "None"
            AnonymousLinkExpirationInDays               = "12"
            OverrideTenantAnonymousLinkExpirationPolicy = $true
        }
        SPOSite ecd9c36d-d67b-46e6-801d-6faf145fd1d5
        {
            Url                                         = "https://office365dsc.sharepoint.com/sites/testsite2"
            StorageQuota                                = 26214400
            LocaleId                                    = 1033
            Template                                    = "STS#3"
            GlobalAdminAccount                          = $credsGlobalAdmin
            Owner                                       = "admin@Office365DSC.onmicrosoft.com"
            CompatibilityLevel                          = 15
            Title                                       = "TestSite"
            Ensure                                      = "Present"
            DenyAddAndCustomizePages                    = $false
            StorageQuotaWarningLevel                    = 25574400
            LockState                                   = "Unlock"
            SharingCapability                           = "Disabled"
            CommentsOnSitePagesDisabled                 = $false
            SocialBarOnSitePagesDisabled                = $false
            DisableAppViews                             = "NotDisabled"
            DisableCompanyWideSharingLinks              = "NotDisabled"
            DisableFlows                                = "NotDisabled"
            RestrictedToGeo                             = "BlockMoveOnly"
            SharingDomainRestrictionMode                = "None"
            SharingAllowedDomainList                    = ""
            SharingBlockedDomainList                    = ""
            ShowPeoplePickerSuggestionsForGuestUsers    = $false
            DefaultSharingLinkType                      = "None"
            DefaultLinkPermission                       = "None"
            AnonymousLinkExpirationInDays               = "0"
            OverrideTenantAnonymousLinkExpirationPolicy = $true
        }
        SPOSite 6603245d-2cf0-45fa-b2ce-46060b2ffaca
        {
            Url                                         = "https://office365dsc.sharepoint.com/sites/testsite3"
            StorageQuota                                = 26214400
            LocaleId                                    = 1033
            Template                                    = "STS#3"
            GlobalAdminAccount                          = $credsGlobalAdmin
            Owner                                       = "admin@Office365DSC.onmicrosoft.com"
            CompatibilityLevel                          = 15
            Title                                       = "TestSite"
            Ensure                                      = "Present"
            DenyAddAndCustomizePages                    = $false
            StorageQuotaWarningLevel                    = 25574400
            LockState                                   = "Unlock"
            SharingCapability                           = "ExternalUserSharingOnly"
            CommentsOnSitePagesDisabled                 = $false
            SocialBarOnSitePagesDisabled                = $false
            DisableAppViews                             = "NotDisabled"
            DisableCompanyWideSharingLinks              = "NotDisabled"
            DisableFlows                                = "NotDisabled"
            RestrictedToGeo                             = "BlockMoveOnly"
            SharingDomainRestrictionMode                = "None"
            SharingAllowedDomainList                    = ""
            SharingBlockedDomainList                    = ""
            ShowPeoplePickerSuggestionsForGuestUsers    = $false
            DefaultSharingLinkType                      = "None"
            DefaultLinkPermission                       = "None"
            AnonymousLinkExpirationInDays               = "30"
            OverrideTenantAnonymousLinkExpirationPolicy = $true
        }
        SPOSite ff3f784a-5611-4f61-81a4-4e17b1ee382b
        {
            Url                                         = "https://office365dsc.sharepoint.com/sites/testsite4"
            StorageQuota                                = 26214400
            LocaleId                                    = 1033
            Template                                    = "STS#3"
            GlobalAdminAccount                          = $credsGlobalAdmin
            Owner                                       = "admin@Office365DSC.onmicrosoft.com"
            CompatibilityLevel                          = 15
            Title                                       = "TestSite"
            Ensure                                      = "Present"
            DenyAddAndCustomizePages                    = $false
            StorageQuotaWarningLevel                    = 25574400
            LockState                                   = "Unlock"
            SharingCapability                           = "ExistingExternalUserSharingOnly"
            CommentsOnSitePagesDisabled                 = $false
            SocialBarOnSitePagesDisabled                = $false
            DisableAppViews                             = "NotDisabled"
            DisableCompanyWideSharingLinks              = "NotDisabled"
            DisableFlows                                = "NotDisabled"
            RestrictedToGeo                             = "BlockMoveOnly"
            SharingDomainRestrictionMode                = "None"
            SharingAllowedDomainList                    = ""
            SharingBlockedDomainList                    = ""
            ShowPeoplePickerSuggestionsForGuestUsers    = $false
            DefaultSharingLinkType                      = "None"
            DefaultLinkPermission                       = "None"
            AnonymousLinkExpirationInDays               = "12"
            OverrideTenantAnonymousLinkExpirationPolicy = $true
        }
        SPOSite dedbecc0-f869-4e8b-8518-f4d15e6257d7
        {
            Url                                         = "https://office365dsc.sharepoint.com/sites/testsite5"
            StorageQuota                                = 26214400
            LocaleId                                    = 1033
            Template                                    = "STS#3"
            GlobalAdminAccount                          = $credsGlobalAdmin
            Owner                                       = "admin@Office365DSC.onmicrosoft.com"
            CompatibilityLevel                          = 15
            Title                                       = "TestSite"
            Ensure                                      = "Present"
            DenyAddAndCustomizePages                    = $false
            StorageQuotaWarningLevel                    = 25574400
            LockState                                   = "Unlock"
            SharingCapability                           = "ExistingExternalUserSharingOnly"
            CommentsOnSitePagesDisabled                 = $false
            SocialBarOnSitePagesDisabled                = $false
            DisableAppViews                             = "NotDisabled"
            DisableCompanyWideSharingLinks              = "NotDisabled"
            DisableFlows                                = "NotDisabled"
            RestrictedToGeo                             = "BlockMoveOnly"
            SharingDomainRestrictionMode                = "None"
            SharingAllowedDomainList                    = ""
            SharingBlockedDomainList                    = ""
            ShowPeoplePickerSuggestionsForGuestUsers    = $false
            DefaultSharingLinkType                      = "None"
            DefaultLinkPermission                       = "None"
            AnonymousLinkExpirationInDays               = "12"
            OverrideTenantAnonymousLinkExpirationPolicy = $false
        }
    }
}
```

