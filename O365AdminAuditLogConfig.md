# O365AdminAuditLogConfig

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **Ensure** | write | string | 'Present' is the only value accepted, configurations using 'Ensure = 'Absent'' will throw an Error! |Present, Absent|
| **UnifiedAuditLogIngestionEnabled** | Required | string | Determins if Unified Audit Log Ingestion is enabled |Enabled, Disabled|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

# O365AdminAuditLogConfig

### Description

This resource configures Security and Compliance Center Admin Audit Log.

## Parameters

    Ensure
      - Required: No (Defaults to 'Present')
      - Description: `Present` is the only value accepted.
          Configurations using `Ensure = 'Absent'` will throw an Error!

    IsSingleInstance
      - Required: Yes
      - Description: Single instance resource, the value must be 'Yes'

    GlobalAdminAccount
      - Required: Yes
      - Description: Credentials of the SharePoint Global Admin

    UnifiedAuditLogIngestionEnabled
      - Required: Yes
      - Description: Determins if Unified Audit Log Ingestion is Enabled or Disabled

## Example

```PowerShell
        O365AdminAuditLogConfig EnableUnifiedAuditLog {
            IsSingleInstance                = 'Yes'
            Ensure                          = 'Present'
            UnifiedAuditLogIngestionEnabled = 'Enabled'
            GlobalAdminAccount              = $GlobalAdminAccount
        }
```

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
        O365AdminAuditLogConfig Settings
        {
            IsSingleInstance                = "Yes"
            UnifiedAuditLogIngestionEnabled = "Enabled"
            Ensure                          = "Present"
            GlobalAdminAccount              = $credsGlobalAdmin
        }
    }
}
```

