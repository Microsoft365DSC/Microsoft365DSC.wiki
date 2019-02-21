# EXOMailboxSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | string | The display name of the Shared Mailbox ||
| **TimeZone** | Write | string | The name of the Time Zone to assign to the mailbox ||
| **Locale** | Write | string | The code of the Locale to assign to the mailbox ||
| **Ensure** | Write | string | Present ensures the group exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource configures settings on Mailboxes
such as the Regional settings and its timezone.


