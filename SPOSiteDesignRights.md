# SPOSiteDesignRights

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **SiteDesignTitle** | Key | string | The title of the site design ||
| **UserPrincipals** | Write | string[] | List of user principals with seperated by commas to site design rights. ||
| **Rights** | Write | string | Rights to grant user principals on site design rights. |View, None|
| **Ensure** | Write | String | Used to add or remove list of users from site design rights. |Present, Absent|
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Office365 Tenant Admin. ||

# SPOSiteDesignRights

### Description

This resource configures rights on Site Designs.

## Parameters

    Ensure
      - Required: No (Defaults to 'Present')
      - Description: `Present` or `Absent` are the only value accepted.
          Absent will remove user principals from site design rights
          Present will add user principals to site design rights

    SiteDesignTitle
      - Required: Yes
      - Description: Title of the Site Design

    UserPrincipals
      - Required: Yes
      - Description: List of users with permissions to Site Design.

    Rights
      - Required: Yes
      - Description: Values can be view or none

    Tenant Admin Url
      - Required: Yes
      - Description: Url to tenant admin site

    GlobalAdminAccount
      - Required: Yes
      - Description: Credentials of the Office365 Tenant Admin

## Example

```PowerShell
        SiteDesignRights MySiteDesignRights {
            SiteDesignTitle                      = 'Customer List'
            Ensure                               = 'Present'
            UserPrincipals                       = 'jdoe@contoso.com'
            Rights                               = 'View'
            CentralAdminUrl                      = 'https://contoso-admin.sharepoint.com'
            GlobalAdminAccount                   = $GlobalAdminAccount
        }
```


