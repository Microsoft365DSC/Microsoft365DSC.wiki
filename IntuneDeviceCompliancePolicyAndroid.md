# IntuneDeviceCompliancePolicyAndroid

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | String | Display name of the Android device compliance policy. ||
| **Description** | Write | String | Description of the Android device compliance policy. ||
| **PasswordRequired** | Write | Boolean | PasswordRequired of the Android device compliance policy. ||
| **PasswordMinimumLength** | Write | UInt32 | PasswordMinimumLength of the Android device compliance policy. ||
| **PasswordRequiredType** | Write | String | PasswordRequiredType of the Android device compliance policy. |deviceDefault, alphabetic, alphanumeric, alphanumericWithSymbols, lowSecurityBiometric, numeric, numericComplex, any|
| **RequiredPasswordComplexity** | Write | String | RequiredPasswordComplexity of the Android device compliance policy. |none, low, medium, high|
| **PasswordMinutesOfInactivityBeforeLock** | Write | UInt32 | PasswordMinutesOfInactivityBeforeLock of the Android device compliance policy. ||
| **PasswordExpirationDays** | Write | UInt32 | PasswordExpirationDays of the Android device compliance policy. ||
| **PasswordPreviousPasswordBlockCount** | Write | UInt32 | PasswordPreviousPasswordBlockCount of the Android device compliance policy. ||
| **PasswordSignInFailureCountBeforeFactoryReset** | Write | UInt32 | PasswordSignInFailureCountBeforeFactoryReset of the Android device compliance policy. ||
| **SecurityPreventInstallAppsFromUnknownSources** | Write | Boolean | SecurityPreventInstallAppsFromUnknownSources of the Android device compliance policy. ||
| **SecurityDisableUsbDebugging** | Write | Boolean | SecurityDisableUsbDebugging of the Android device compliance policy. ||
| **SecurityRequireVerifyApps** | Write | Boolean | SecurityRequireVerifyApps of the Android device compliance policy. ||
| **DeviceThreatProtectionEnabled** | Write | Boolean | DeviceThreatProtectionEnabled of the Android device compliance policy. ||
| **DeviceThreatProtectionRequiredSecurityLevel** | Write | String | DeviceThreatProtectionRequiredSecurityLevel of the Android device compliance policy. |unavailable, secured, low, medium, high, notSet|
| **AdvancedThreatProtectionRequiredSecurityLevel** | Write | String | AdvancedThreatProtectionRequiredSecurityLevel of the Android device compliance policy. |unavailable, secured, low, medium, high, notSet|
| **SecurityBlockJailbrokenDevices** | Write | Boolean | SecurityBlockJailbrokenDevices of the Android device compliance policy. ||
| **SecurityBlockDeviceAdministratorManagedDevices** | Write | Boolean | SecurityBlockDeviceAdministratorManagedDevices of the Android device compliance policy. ||
| **OsMinimumVersion** | Write | String | OsMinimumVersion of the Android device compliance policy. ||
| **OsMaximumVersion** | Write | String | OsMaximumVersion of the Android device compliance policy. ||
| **MinAndroidSecurityPatchLevel** | Write | String | MinAndroidSecurityPatchLevel of the Android device compliance policy. ||
| **StorageRequireEncryption** | Write | Boolean | StorageRequireEncryption of the Android device compliance policy. ||
| **SecurityRequireSafetyNetAttestationBasicIntegrity** | Write | Boolean | SecurityRequireSafetyNetAttestationBasicIntegrity of the Android device compliance policy. ||
| **SecurityRequireSafetyNetAttestationCertifiedDevice** | Write | Boolean | SecurityRequireSafetyNetAttestationCertifiedDevice of the Android device compliance policy. ||
| **SecurityRequireGooglePlayServices** | Write | Boolean | SecurityRequireGooglePlayServices of the Android device compliance policy. ||
| **SecurityRequireUpToDateSecurityProviders** | Write | Boolean | SecurityRequireUpToDateSecurityProviders of the Android device compliance policy. ||
| **SecurityRequireCompanyPortalAppIntegrity** | Write | Boolean | SecurityRequireCompanyPortalAppIntegrity of the Android device compliance policy. ||
| **ConditionStatementId** | Write | String | ConditionStatementId of the Android device compliance policy. ||
| **RestrictedApps** | Write | String | RestrictedApps of the Android device compliance policy. ||
| **RoleScopeTagIds** | Write | String | RoleScopeTagIds of the Android device compliance policy. ||
| **Ensure** | Write | String | Present ensures the policy exists, absent ensures it is removed. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Intune Admin ||

# IntuneAndroidDeviceCompliancePolicy

This resource configures the Intune compliance policies for Android devices.

## Examples

### Example 1

This example creates a new Device Compliance Policy for Android devices

```powershell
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
        IntuneDeviceCompliancePolicyAndroid a58cdba9-c410-4ba4-b7d2-3a09593b5d84
        {
            Description                                        = "";
            DeviceThreatProtectionEnabled                      = $False;
            DeviceThreatProtectionRequiredSecurityLevel        = "unavailable";
            DisplayName                                        = "Test Policy";
            Ensure                                             = "Present";
            GlobalAdminAccount                                 = $Credsglobaladmin;
            osMinimumVersion                                   = "7";
            PasswordExpirationDays                             = 90;
            PasswordMinimumLength                              = 6;
            PasswordMinutesOfInactivityBeforeLock              = 5;
            PasswordPreviousPasswordBlockCount                 = 10;
            PasswordRequired                                   = $True;
            PasswordRequiredType                               = "deviceDefault";
            SecurityBlockJailbrokenDevices                     = $False;
            SecurityDisableUsbDebugging                        = $False;
            SecurityPreventInstallAppsFromUnknownSources       = $False;
            SecurityRequireCompanyPortalAppIntegrity           = $False;
            SecurityRequireGooglePlayServices                  = $False;
            SecurityRequireSafetyNetAttestationBasicIntegrity  = $False;
            SecurityRequireSafetyNetAttestationCertifiedDevice = $False;
            SecurityRequireUpToDateSecurityProviders           = $False;
            SecurityRequireVerifyApps                          = $False;
            StorageRequireEncryption                           = $True;
        }
    }
}
```

### Example 2

This example removes an existing Device Compliance Policy for iOs devices

```powershell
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
        IntuneDeviceCompliancePolicyAndroid RemoveDeviceCompliancePolicyAndroid
        {
            DisplayName          = "Test Android Device Compliance Policy"
            Ensure               = "Absent"
            GlobalAdminAccount   = $credsGlobalAdmin;
        }
    }
}
```

