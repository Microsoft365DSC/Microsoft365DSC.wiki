# SPOSharingSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **SharingCapability** | Write | string | Configures anonymous link types for folders |ExternalUserAndGuestSharing, Disabled, ExternalUserSharingOnly|
| **ShowEveryoneClaim** | Write | boolean | Enables the administrator to hide the Everyone claim in the People Picker. ||
| **ShowAllUsersClaim** | Write | boolean | Enables the administrator to hide the All Users claim groups in People Picker. ||
| **ShowEveryoneExceptExternalUsersClaim** | Write | boolean | Enables the administrator to hide the Everyone except external users claim in the People Picker. ||
| **ProvisionSharedWithEveryoneFolder** | Write | boolean | Creates a Shared with Everyone folder in every user's new OneDrive for Business document library. ||
| **EnableGuestSignInAcceleration** | Write | boolean | Accelerates guest-enabled site collections as well as member-only site collections when the SignInAccelerationDomain parameter is set. ||
| **BccExternalSharingInvitations** | Write | boolean | When the feature is enabled, all external sharing invitations that are sent will blind copy the e-mail messages listed in the BccExternalSharingsInvitationList. ||
| **BccExternalSharingInvitationsList** | Write | string | Specifies a list of e-mail addresses to be BCC'd when the BCC for External Sharing feature is enabled.Multiple addresses can be specified by creating a comma separated list with no spaces. ||
| **RequireAnonymousLinksExpireInDays** | Write | uint32 | Specifies all anonymous links that have been created (or will be created) will expire after the set number of days . ||
| **SharingAllowedDomainList** | Write | string | Specifies a list of email domains that is allowed for sharing with the external collaborators. Use the space character as the delimiter for entering multiple values. For example, â€œcontoso.com fabrikam.comâ€.  ||
| **SharingBlockedDomainList** | Write | string | Specifies a list of email domains that is blocked or prohibited for sharing with the external collaborators. Use space character as the delimiter for entering multiple values. For example, â€œcontoso.com fabrikam.comâ€.  ||
| **SharingDomainRestrictionMode** | Write | string | Specifies the external sharing mode for domains. |None, AllowList, BlockList|
| **DefaultSharingLinkType** | Write | string | Lets administrators choose what type of link appears is selected in the â€œGet a linkâ€ sharing dialog box in OneDrive for Business and SharePoint Online |None, Direct, Internal, AnonymousAccess|
| **PreventExternalUsersFromResharing** | Write | boolean | Allow or deny external users re-sharing ||
| **ShowPeoplePickerSuggestionsForGuestUsers** | Write | boolean | Enables the administrator to hide the guest users claim in the People Picker. ||
| **FileAnonymousLinkType** | Write | string | Configures anonymous link types for files |View, Edit|
| **FolderAnonymousLinkType** | Write | string | Configures anonymous link types for folders |View, Edit|
| **NotifyOwnersWhenItemsReshared** | Write | boolean | When this parameter is set to $true and another user re-shares a document from a userâ€™s OneDrive for Business, the OneDrive for Business owner is notified by e-mail. ||
| **DefaultLinkPermission** | Write | string | Specifies the link permission on the tenant level. |View, Edit|
| **RequireAcceptingAccountMatchInvitedAccount** | Write | boolean | Ensures that an external user can only accept an external sharing invitation with an account matching the invited email address.Administrators who desire increased control over external collaborators should consider enabling this feature. False (default) - When a document is shared with an external user, bob@contoso.com, it can be accepted by any user with access to the invitation link in the original e-mail.True - User must accept this invitation with bob@contoso.com. ||
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **Ensure** | Write | String | Only accepted value is 'Present'. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||


# SPO Sharing Settings

This resource allows users to configure and monitor the sharing settings for
your SPO tenant sharing settings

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
        SPOSharingSettings MyTenant
        {
            IsSingleInstance                              = "Yes"
            CentralAdminUrl                               = "https://o365dsc1-admin.sharepoint.com"
            GlobalAdminAccount                            = $credsGlobalAdmin
            SharingCapability                             = 'ExternalUserSharingOnly'
            ShowEveryoneClaim                             = $false
            ShowAllUsersClaim                             = $false
            ShowEveryoneExceptExternalUsersClaim          = $true
            ProvisionSharedWithEveryoneFolder             = $false
            EnableGuestSignInAcceleration                 = $false
            BccExternalSharingInvitations                 = $false
            BccExternalSharingInvitationsList             = ""
            RequireAnonymousLinksExpireInDays             = 730
            SharingAllowedDomainList                      = "contoso.com"
            SharingBlockedDomainList                      = "contoso.com"
            SharingDomainRestrictionMode                  = "None"
            DefaultSharingLinkType                        = "AnonymousAccess"
            PreventExternalUsersFromResharing             = $false
            ShowPeoplePickerSuggestionsForGuestUsers      = $false
            FileAnonymousLinkType                         = "Edit"
            FolderAnonymousLinkType                       = "Edit"
            NotifyOwnersWhenItemsReshared                 = $true
            DefaultLinkPermission                         ="View"
            RequireAcceptingAccountMatchInvitedAccount    = $false
            Ensure                                        = "Present"
        }
    }
}
```

