Office365DSC is a PowerShell Desired State Configuration module that is distributed on the [PowerShell Gallery](https://www.powershellgallery.com/packages/Office365DSC/). The module helps small to large organizations automate the configuration, the compliance, the extraction and the documentation of Office 365 tenants.

![Configuration as Code](https://i2.wp.com/nikcharlebois.com/wp-content/uploads/2019/07/Configascode.png)
## Automate Configuration Settings

The Office365DSC module allows Office 365 administrators to define how the configuration of the various workloads (SharePoint, Exchange, Security & Compliance, Teams, etc.), and apply the configuration in an automated way. For example, administrator that which to deploy a new Search Managed Property to their SharePoint Online workload, can do so with similar lines of code:

```powershell
SPOSearchManagedProperty SearchMP
{
    Searchable                  = $True
    FullTextIndex               = ""
    MappedCrawledProperties     = @()
    GlobalAdminAccount          = $credsGlobalAdmin
    LanguageNeutralTokenization = $True
    CompanyNameExtraction       = $False
    AllowMultipleValues         = $True
    Aliases                     = $True
    Queryable                   = $True
    Name                        = "TestManagedProperty"
    Safe                        = $True
    Description                 = "Description of item"
    FinerQueryTokenization      = $True
    Retrievable                 = $True
    Type                        = "Text"
    CompleteMatching            = $True
    FullTextContext             = 4
    Sortable                    = "Yes"
    Refinable                   = "Yes"
    Ensure                      = "Present"
    TokenNormalization          = $True
}
```