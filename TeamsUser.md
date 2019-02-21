# TeamsUser

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **GroupID** | Key | string | Team group ID  ||
| **User** | Required | string | UPN of user to add to Team ||
| **Role** | Write | String | User role in Team |Member, Owner|
| **Ensure** | Write | String | Present ensures the Team user exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to add new users to a team


