# SPOApp

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Identity** | Key | String | The name of the App. ||
| **Path** | Required | String | The path the the app package on disk. ||
| **Publish** | Write | Boolean | This will deploy/trust an app into the app catalog. ||
| **Overwrite** | Write | Boolean | Overwrites the existing app package if it already exists. ||
| **Ensure** | Write | String | Present ensures the site collection exists, absent ensures it is removed |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to deploy App instances in the
App Catalog.

## Examples

### Example 1

This example is used to test new resources and showcase the usage of new resources being worked on.
It is not meant to use as a production baseline.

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
        SPOApp ee4a977d-4d7d-4968-9238-2a1702aa699c
        {
            Identity           = "DemoApp"
            Path               = "C:\Demo\DemoApp.sppkg"
            Publish            = $true
            GlobalAdminAccount = $credsGlobalAdmin
            Ensure             = "Present"
        }

        SPOApp ee4a977d-4eee-4968-9238-2a1702aa1234
        {
            Identity           = "DemoApp2"
            Path               = "C:\Demo\DemoApp2.app"
            Publish            = $true
            GlobalAdminAccount = $credsGlobalAdmin
            Ensure             = "Present"
        }
    }
}
```

