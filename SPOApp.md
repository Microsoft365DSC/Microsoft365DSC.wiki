# SPOApp

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Identity** | Key | string | The name of the App. ||
| **Path** | Required | string | The path the the app package on disk. ||
| **Publish** | Write | boolean | This will deploy/trust an app into the app catalog. ||
| **Overwrite** | Write | boolean | Overwrites the existing app package if it already exists. ||
| **Ensure** | Write | string | Present ensures the site collection exists, absent ensures it is removed |Present, Absent|
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to deploy App instances in the
App Catalog.


