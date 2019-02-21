# EXOMailTips

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Organization** | Key | String |  ||
| **MailTipsAllTipsEnabled** | Write | Boolean | Specifies whether MailTips are enabled. ||
| **MailTipsGroupMetricsEnabled** | Write | Boolean | Specifies whether MailTips that rely on group metrics data are enabled. ||
| **MailTipsLargeAudienceThreshold** | Write | UInt32 | Specifies what a large audience is. ||
| **MailTipsMailboxSourcedTipsEnabled** | Write | Boolean | Specifies whether MailTips that rely on mailbox data (out-of-office or full mailbox) are enabled. ||
| **MailTipsExternalRecipientsTipsEnabled** | Write | Boolean | Specifies whether MailTips for external recipients are enabled. ||
| **Ensure** | Write | String |  |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

## Description

This resource allows to configure Mailtips behaviors in Exchange Online.


