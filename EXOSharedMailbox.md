# EXOSharedMailbox

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | string | The display name of the Shared Mailbox ||
| **PrimarySMTPAddress** | Write | string | The primary email address of the Shared Mailbox ||
| **Aliases** | Write | string[] | Aliases for the Shared Mailbox ||
| **Ensure** | Write | string | Present ensures the group exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to create Office 365 Shared Mailboxes.


