# EXOSafeAttachmentRule

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Identity** | Key | String | The Identity parameter specifies the name of the SafeAttachment rule that you want to modify. ||
| **SafeAttachmentPolicy** | Required | String | The SafeAttachmentPolicy parameter specifies the name of the SafeAttachment policy that's associated with the SafeAttachment rule. ||
| **Enabled** | Write | Boolean | Specify if this rule should be enabled. Default is $true. ||
| **Priority** | Write | uint32 | The Priority parameter specifies a priority value for the rule that determines the order of rule processing. A lower integer value indicates a higher priority, the value 0 is the highest priority, and rules can't have the same priority value. ||
| **Comments** | Write | String | The Comments parameter specifies informative comments for the rule, such as what the rule is used for or how it has changed over time. The length of the comment can't exceed 1024 characters. ||
| **ExceptIfRecipientDomainIs** | Write | String[] | The ExceptIfRecipientDomainIs parameter specifies an exception that looks for recipients with email address in the specified domains. You can specify multiple domains separated by commas. ||
| **ExceptIfSentTo** | Write | String[] | The ExceptIfSentTo parameter specifies an exception that looks for recipients in messages. You can use any value that uniquely identifies the recipient. ||
| **ExceptIfSentToMemberOf** | Write | String[] | The ExceptIfSentToMemberOf parameter specifies an exception that looks for messages sent to members of groups. You can use any value that uniquely identifies the group. ||
| **RecipientDomainIs** | Write | String[] | The RecipientDomainIs parameter specifies a condition that looks for recipients with email address in the specified domains. You can specify multiple domains separated by commas. ||
| **SentTo** | Write | String[] | The SentTo parameter specifies a condition that looks for recipients in messages. You can use any value that uniquely identifies the recipient. ||
| **SentToMemberOf** | Write | String[] | The SentToMemberOf parameter looks for messages sent to members of groups. You can use any value that uniquely identifies the group. ||
| **Ensure** | Write | String | Specify if this rule should exist or not. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# EXOSafeAttachmentRule

### Description

This resource configures an Safe Attachment Rule in Exchange Online.

## Parameters

    SafeAttachmentPolicy
      - Required: Yes
      - Description: The Identity of the SafeAttachment Policy to associate
        with this SafeAttachment Rule.

    Ensure
      - Required: No (Defaults to 'Present')
      - Description: Specifies if the configuration should be
        `Present` or `Absent`

    GlobalAdminAccount
      - Required: Yes
      - Description: Credentials of an Office365 Global Admin

    Identity
      - Required: Yes
      - Description: Name of the Safe Attachment Rule

## Example

```PowerShell
        EXOSafeAttachmentRule TestSafeAttachmentRule {
            Ensure = 'Present'
            Identity = 'TestRule'
            GlobalAdminAccount = $GlobalAdminAccount
            SafeAttachmentPolicy = 'TestPolicy'
            Enabled = $true
            Priority = 0
            RecipientDomainIs = @('contoso.com')
        }
```


