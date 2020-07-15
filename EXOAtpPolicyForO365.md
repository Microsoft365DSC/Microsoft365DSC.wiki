# EXOAtpPolicyForO365

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **Identity** | Write | String | The Identity parameter specifies the ATP policy that you want to modify. There's only one policy named Default. ||
| **Ensure** | Write | String | Since there is only one policy, the default policy, this must be set to 'Present' |Present|
| **AllowClickThrough** | Write | Boolean | The AllowClickThrough parameter specifies whether to allow users to click through to the original blocked URL in Office 365 ProPlus. Default is $true. ||
| **BlockUrls** | Write | StringArray[] | The BlockUrls parameter specifies the URLs that are always blocked by Safe Links scanning. You can specify multiple values separated by commas. ||
| **EnableATPForSPOTeamsODB** | Write | Boolean | The EnableATPForSPOTeamsODB parameter specifies whether ATP is enabled for SharePoint Online, OneDrive for Business and Microsoft Teams. Default is $false. ||
| **EnableSafeLinksForClients** | Write | Boolean | The EnableSafeLinksForClients parameter specifies whether Safe Links is enabled for Office 365 ProPlus clients. Default is $false. ||
| **TrackClicks** | Write | Boolean | The TrackClicks parameter specifies whether to track user clicks related to blocked URLs. Default is $true. ||
| **GlobalAdminAccount** | Write | PSCredential | Credentials of the Exchange Global Admin ||
| **ApplicationId** | Write | String | Id of the Azure Active Directory application to authenticate with. ||
| **TenantId** | Write | String | Id of the Azure Active Directory tenant used for authentication. ||
| **CertificateThumbprint** | Write | String | Thumbprint of the Azure Active Directory application's authentication certificate to use for authentication. ||
| **CertificatePassword** | Write | PSCredential | Username can be made up to anything but password will be used for CertificatePassword ||
| **CertificatePath** | Write | String | Path to certificate used in service principal usually a PFX file. ||

# EXOAtpPolicyForO365

### Description

This resource configures the Advanced Threat Protection (ATP) policy
in Office 365.  Tenant must be subscribed to ATP.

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
- Description: Credentials of the Office 365 Global Admin

Identity

- Required: No
- Description: The Identity parameter specifies the ATP policy that you
  want to modify. There's only one policy namd Default.

AllowClickThrough

- Required: No
- Description: The AllowClickThrough parameter specifies whether to allow
  users to click through to the original blocked URL in
  Office 365 ProPlus. The default value is $true

BlockUrls

- Required: No
- Description: The BlockUrls parameter specifies the URLs that are
  always blocked by Safe Links scanning.
  You can specify multiple values separated by commas.

EnableATPForSPOTeamsODB

- Required: No
- Description: The EnableATPForSPOTeamsODB parameter specifies whether
  ATP is enabled for SharePoint Online, OneDrive for Business and
  Microsoft Teams. The default value is $false

EnableSafeLinksForClients

- Required: No
- Description: The EnableSafeLinksForClients parameter specifies whether
   Safe Links is enabled for Office 365 ProPlus clients.
   The default value is $false

TrackClicks

- Required: No
- Description: The TrackClicks parameter specifies whether to track user
  clicks related to blocked URLs. The default value is $false

## Example

```PowerShell
        EXOAtpPolicyForO365 AtpConfigExample {
            IsSingleInstance                = 'Yes'
            Ensure                          = 'Present'
            Identity                        = 'Default'
            GlobalAdminAccount              = $GlobalAdminAccount
            AllowClickThrough               = $true
            BlockUrls                       = @('test1.badurl.com','test2.badurl.com')
            EnableATPForSPOTeamsODB         = $true
            EnableSafeLinksForClients       = $true
            TrackClicks                     = $true
        }
```


