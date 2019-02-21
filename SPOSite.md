# SPOSite

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Url** | Key | string | The URL of the site collection ||
| **Owner** | Write | string | The username of the site collection administrator ||
| **StorageQuota** | Write | uint32 | The resource quota to apply to the site collection ||
| **Title** | Write | string | The title of the site ||
| **CompatibilityLevel** | Write | uint32 | The compatibility level of the site ||
| **LocaleId** | Write | uint32 | The locale code of the site ||
| **ResourceQuota** | Write | uint32 | The resource quota to apply to the site collection ||
| **Template** | Write | string | The template to apply to the site collection ||
| **TimeZoneId** | Write | uint32 | Id ot the Timezone to assign to this site collection ||
| **Ensure** | Write | string | Present ensures the site collection exists, absent ensures it is removed |Present, Absent|
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to create and monitor SharePoint Online Site Collections.


