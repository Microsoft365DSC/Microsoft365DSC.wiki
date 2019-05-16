# ODSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **CentralAdminUrl** | Key | string | The Url of the SharePoint Online tenant administration ||
| **OneDriveStorageQuota** | Write | uint32 | The resource quota to apply to the OneDrive sites ||
| **OrphanedPersonalSitesRetentionPeriod** | Write | uint32 | Number of days after a user's account is deleted that their OneDrive for Business content will be deleted. ||
| **OneDriveForGuestsEnabled** | Write | Boolean | Enable guest acess for OneDrive ||
| **NotifyOwnersWhenInvitationsAccepted** | Write | Boolean | When true and when an external user accepts an invitation to a resource in a userâ€™s OneDrive for Business owner is notified by e-mail ||
| **NotificationsInOneDriveForBusinessEnabled** | Write | Boolean | Turn notifications on/off OneDrive ||
| **ODBMembersCanShare** | Write | String | Lets administrators set policy on re-sharing behavior in OneDrive for Business |On, Off, Unspecified|
| **ODBAccessRequests** | Write | String | Lets administrators set policy on access requests and requests to share in OneDrive for Business |On, Off, Unspecified|
| **BlockMacSync** | Write | Boolean | Block sync client on Mac ||
| **DisableReportProblemDialog** | Write | Boolean | Disable dialog box ||
| **DomainGuids** | Write | String | Safe domain list ||
| **ExcludedFileExtensions** | Write | String[] | Exclude files from being synced to OneDrive ||
| **GrooveBlockOption** | Write | String | Groove block options |OptOut, HardOptIn, SoftOptIn|
| **Ensure** | Write | String | Present ensures the user exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

# ODSettings

### Description

This resource allows admins to manage blocked file types,
blocked domains and MAC Sync.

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
        ODSettings OneDriveSettings
        {
            CentralAdminUrl                           = "https://o365dsc1-admin.sharepoint.com"
            GlobalAdminAccount                        = $credsGlobalAdmin
            OneDriveStorageQuota                      = "1024"
            ExcludedFileExtensions                    = @("pst")
            DomainGuids                               = "786548dd-877b-4760-a749-6b1efbc1190a"
            GrooveBlockOption                         = "OptOut"
            DisableReportProblemDialog                = $true
            BlockMacSync                              = $true
            OrphanedPersonalSitesRetentionPeriod      = "45"
            OneDriveForGuestsEnabled                  = $false
            ODBAccessRequests                         = "On"
            ODBMembersCanShare                        = "On"
            NotifyOwnersWhenInvitationsAccepted       = $false
            NotificationsInOneDriveForBusinessEnabled = $false
            Ensure                                    = "Present"
        }
    }
}
```

