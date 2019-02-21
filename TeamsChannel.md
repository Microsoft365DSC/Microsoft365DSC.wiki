# TeamsChannel

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **GroupID** | Key | string | Team GroupID for channel ||
| **DisplayName** | Write | string | Current channel name ||
| **NewDisplayName** | Write | string | Used to update current channel name ||
| **Description** | Write | string | Channel description ||
| **Ensure** | Write | String | Present ensures the Team channel exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to add and update channels in existing Teams.


