# EXOSharingPolicy

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | The Name parameter specifies the unique name of the sharing policy. The maximum length is 64 characters. ||
| **Default** | Write | Boolean | The Default switch specifies that the sharing policy is the default sharing policy for all mailboxes. ||
| **Enabled** | Write | Boolean | The Enabled parameter specifies whether to enable the sharing policy. Valid values for this parameter are $true or $false. ||
| **Domains** | Write | StringArray[] | The Domains parameter specifies domains to which this policy applies and the sharing policy action. ||
| **Ensure** | Write | String | Specify if the Sharing Policy should exist or not. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# EXOSharingPolicy

### Description

This resource configures Sharing Policies in Exchange Online.


