# EXOAvailabilityConfig

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **OrgWideAccount** | Key | String | Specify the OrgWideAccount for the AvailabilityConfig. ||
| **Ensure** | Write | String | Specify if the AvailabilityConfig should exist or not. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# EXOAvailabilityConfig

### Description

This resource configures the Availability Config in Exchange Online.

## Parameters

Ensure

- Required: No (Defaults to 'Present')
- Description: Specifies whether the configured AvailabilityConfig
  should be Present or Absent.

GlobalAdminAccount

- Required: Yes
- Description: Credentials of an Office365 Global Admin

OrgWideAccount

- Required: Yes
- Description: The OrgWideAccount parameter specifies an account or security group that has permission to issue proxy Availability service requests on an organization-wide basis.

## Example

```PowerShell
EXOAvailabilityConfig ExampleAvailabilityConfig {
    Ensure              = 'Present'
    OrgWideAccount      = 'johndoe'
    GlobalAdminAccount  = $GlobalAdminAccount
}
```


