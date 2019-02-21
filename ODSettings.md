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

## Description

This resource allows admins to manage blocked file types,
blocked domains and MAC Sync.


