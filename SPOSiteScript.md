# SPOSiteScript

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Identity** | Key | String | ID of the site Script ||
| **Title** | Write | String | The title of the site script. ||
| **Description** | Write | String | The description of the site script. ||
| **Content** | Write | String | A JSON string containing the site script. ||
| **Ensure** | Write | String | Present ensures the site script exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

# SPOSiteScript

This resource allows users to manage JSON files that specify an ordered list of actions to run when creating the new sites.


