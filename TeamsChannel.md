# TeamsChannel

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DisplayName** | Key | string | Current channel name ||
| **TeamName** | Key | string | Name of the team the Channel belongs to ||
| **NewDisplayName** | Write | string | Used to update current channel name ||
| **Description** | Write | string | Channel description ||
| **Ensure** | Write | String | Present ensures the Team channel exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to add and update channels in existing Teams.


