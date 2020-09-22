# TeamsCallingPolicy

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Identity** | Key | String | Identity of the Teams Calling Policy. ||
| **Description** | Write | String | Description of the Teams Calling Policy. ||
| **AllowPrivateCalling** | Write | Boolean | Controls all calling capabilities in Teams. Turning this off will turn off all calling functionality in Teams. If you use Skype for Business for calling, this policy will not affect calling functionality in Skype for Business. ||
| **AllowVoicemail** | Write | String | Enables inbound calls to be routed to voice mail. Valid options are: AlwaysEnabled, AlwaysDisabled, UserOverride. |AlwaysEnabled, AlwaysDisabled, UserOverride|
| **AllowCallGroups** | Write | Boolean | Enables inbound calls to be routed to call groups. ||
| **AllowDelegation** | Write | Boolean | Enables inbound calls to be routed to delegates; allows delegates to make outbound calls on behalf of the users for whom they have delegated permissions. ||
| **AllowCallForwardingToUser** | Write | Boolean | Enables call forwarding or simultaneous ringing of inbound calls to other users in your tenant. ||
| **AllowCallForwardingToPhone** | Write | Boolean | Enables call forwarding or simultaneous ringing of inbound calls to any phone number. ||
| **AllowWebPSTNCalling** | Write | Boolean | Enables Web PSTN Calling. ||
| **PreventTollBypass** | Write | Boolean | Setting this parameter to True will send calls through PSTN and incur charges rather than going through the network and bypassing the tolls. ||
| **BusyOnBusyEnabledType** | Write | String | Setting this parameter lets you configure how incoming calls are handled when a user is already in a call or conference or has a call placed on hold. New or incoming calls will be rejected with a busy signal. Valid options are: Enabled, Disabled. |Enabled, Disabled|
| **Ensure** | Write | String | Present ensures the policyexists, absent ensures it is removed. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Teams Global Admin ||


# TeamsCallingPolicy

This resource configures a Teams Calling Policy.

## Examples

### Example 1

This example adds a new Teams Calling Policy.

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
        TeamsCallingPolicy CallingPolicy
        {
            Identity                   = 'New Calling Policy'
            AllowPrivateCalling        = $false
            AllowVoicemail             = 'UserOverride'
            AllowCallGroups            = $true
            AllowDelegation            = $true
            AllowCallForwardingToUser  = $false
            AllowCallForwardingToPhone = $true
            PreventTollBypass          = $true
            BusyOnBusyEnabledType      = 'Enabled'
            Ensure                     = 'Present'
            GlobalAdminAccount         = $credsGlobalAdmin
        }
    }
}
```

