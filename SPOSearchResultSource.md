# SPOSearchResultSource

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | string | The Name of the Result Source. ||
| **Description** | Write | string | Description of the Result Source. ||
| **Protocol** | Required | string | The protocol of the Result Source. |Local, Remote, OpenSearch, Exchange|
| **SourceURL** | Write | string | Address of the root site collection of the remote SharePoint farm or Exchange server. ||
| **Type** | Write | string | Select SharePoint Search Results to search over the entire index. Select People Search Results to enable query processing specific to People Search, such as phonetic name matching or nickname matching. Only people profiles will be returned from a People Search source. |SharePoint, People|
| **QueryTransform** | Write | string | Change incoming queries to use this new query text instead. Include the incoming query in the new text by using the query variable '{searchTerms}'. ||
| **ShowPartialSearch** | Write | boolean | Show partial search or not ||
| **UseAutoDiscover** | Write | boolean | Specifies if AutoDiscover should be used for the Exchange Source URL ||
| **Ensure** | Write | string | Present ensures the site collection exists, absent ensures it is removed |Present, Absent|
| **CentralAdminUrl** | Required | string | The Url of the SharePoint Online Central Administration ||
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the SharePoint Global Admin ||

## Description

This resource allows users to create and monitor SharePoint Online Search
Result Sources.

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
    Import-DscResource -ModuleName Office365DSC

    node localhost
    {
        SPOSearchResultSource SearchMP
        {
            Name               = "MyResultSource"
            Description        = "Description of item"
            Protocol           = "Local"
            Type               = "SharePoint"
            GlobalAdminAccount = $credsGlobalAdmin
            Ensure             = "Present"
            CentralAdminUrl    = "https://Office365DSC-admin.sharepoint.com"
        }
    }
}
```

