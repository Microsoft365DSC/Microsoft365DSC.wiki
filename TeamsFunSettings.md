# TeamsFunSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **GroupID** | Key | string | The group id of the team ||
| **AllowGiphy** | Write | string | Allow giphy in team  ||
| **GiphyContentRating** | Write | string | Giphy content rating |Strict, Moderate|
| **AllowStickersAndMemes** | Write | string | Allow stickers and mimes ||
| **AllowCustomMemes** | Write | string | Allow custom memes ||
| **Ensure** | Write | String | Placeholder only not used in resource. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource is used to set Team fun setting on a specific Team


