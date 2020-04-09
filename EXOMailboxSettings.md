# EXOMailboxSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | String | The display name of the Shared Mailbox ||
| **TimeZone** | Write | String | The name of the Time Zone to assign to the mailbox ||
| **Locale** | Write | String | The code of the Locale to assign to the mailbox ||
| **Ensure** | Write | String | Present ensures the Mailbox Settings are applied |Present|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource configures settings on Mailboxes
such as the Regional settings and its timezone.

## Examples

### Example 1

This example is used to test new resources and showcase the usage of new resources being worked on.
It is not meant to use as a production baseline.

```powershell
$ConfigurationData = @{
    AllNodes = @(
        @{
            NodeName = "localhost"
        }
    )
}
Configuration Example
{
    param(
        [Parameter(Mandatory = $true)]
        [PSCredential]
        $credsGlobalAdmin
    )
    Import-DscResource -ModuleName Microsoft365DSC

    node localhost
    {
        EXOMailboxSettings OttawaTeam
        {
            DisplayName        = "Ottawa Employees"
            TimeZone           = "Eastern Standard Time"
            Locale             = "fr-CA"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

