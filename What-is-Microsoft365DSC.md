Microsoft365DSC is a PowerShell Desired State Configuration module that is made available on the [PowerShell Gallery](https://www.powershellgallery.com/packages/Microsoft365DSC/). The module helps small to large organizations automate the configuration, the compliance, the extraction and the documentation of Office 365 tenants.

![Configuration as Code](https://i2.wp.com/nikcharlebois.com/wp-content/uploads/2019/07/Configascode.png)
## Automate Configuration Settings

The Microsoft365DSC module allows Office 365 administrators to define how the configuration of the various workloads (SharePoint, Exchange, Security & Compliance, Teams, etc.), and apply the configuration in an automated way. For example, administrator that which to deploy a new Search Managed Property to their SharePoint Online workload, can do so with similar lines of code (all code examples ca be found on the [Resources List](https://github.com/microsoft/Microsoft365DSC/wiki/Resources-List) wiki page):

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

Just like any other normal PowerShell DSC configuration, your Microsoft365DSC file will need to be compiled into a .MOF file for the Local Configuration Manager to be able to apply it. Once your configuration file has been compiled, you can execute the configuration process by calling into the **Start-DSCConfiguration** PowerShell cmdlet. All configuration resources defined by Microsoft365DSC will make remote calls back to the Microsoft 365 tenant using various underlying frameworks and components (Microsoft Teams PowerShell Module, SharePoint PnP, Azure Active Directory, etc.). It is therefore important that the machine that executes the configuration has internet connectivity back to the Microsoft 365 tenant you are trying to configure. For additional information on how to get started with PowerShell Desired State Configuration, you can refer to the [Introduction to PowerShell Desired State Configuraton](https://channel9.msdn.com/Series/SharePoint-Automation-with-DSC/Video-Introduction-to-PowerShell-DSC) training video.


![Ensuring Compliance](https://i2.wp.com/nikcharlebois.com/wp-content/uploads/2019/07/Monitoring.png)
## Ensuring Compliance

By default, the PowerShell Desired State Configuration engine, known as the **Local Configuration Manager** executes what we call consistency checks every 15 minutes. A consistency check is effectively the process of making sure that the Microsoft 365 Tenant is still configured the way we told him to within our Microsoft365DSC configuration file, and to make sure that no configuration drifts occurred. Several options are available to monitor your Microsoft 365 tenant for configuration drifts. O

### Dedicated Agent
In this scenario, you organization will dedicate a server (Virtual Machine) to deploying the configuration and runing the consistency checks. Consistency checks by default are performed every 15 minutes with DSC. However, this value known as the Configuration Mode Refresh rate, can be increased to up to every 31 days. It is crucial that this dedicated agent has internet connectivity in order to be able to communicate back to your Microsoft 365 tenant.

**Pros**: 
The advantages of using a dedicated agent is that you can leverage Azure Automation DSC to act as a Pull Server to centrally store the configuration of your tenants. In addition to providing you with a central location to store the configuration for what can be multiple tenants, Azure Automation DSC also provides you with some rich reporting on the compliance of your Office 365 tenants. This provides rich reporting dashboards for your user and makes it easy to identify and report on any configuration drifts across any of your environments.
![Azure Automation DSC Monitoring Microsoft 365 Tenants' Compliance](https://i0.wp.com/nikcharlebois.com/wp-content/uploads/2019/07/AzureAutomationTenantCompliance.jpg)

**Cons**: 
This approach requires you to have an active machine that needs to stayed powered-up, just so that it can act as a middle-man and communicate back to your Microsoft 365 tenants remotely and ensure its compliance. This can add unnecessary complexity to your solution and incur additional costs that may be avoided by using one of the approaches discussed below. It is important to note however that it is still, to this day, the only approach that will let you use Azure Automation DSC. 

### Dedicated Container Agent
Another very common approach to executing Microsoft365DSC script and ensure continuous monitoring is to use a container as a dedicated agent. This approach requires you to use a container image that offers a version of PowerShell which comes with the Local Configuration Manager. This means that we are not able to use any Core or Nano images to run our agent from. The recommended Container image at this point is to run the agent as a [mcr.microsoft.com/windows:1903](https://hub.docker.com/_/microsoft-windows) docker image.

**Pros**: 
This approach will reduce the overall cost of having a dedicated agent, compared to the dedicated Virtual Machine approach described above. It also allows you to run several agents, either to scale performance or to manage multiple tenants, on the same container host.

**Cons**:
Although you can run multiple agents at a lower cost using this approach, you still need a container host to exists somewhere which can add complexity to the solution, especially if you are not looking at scaling up performance or monitoring more than 1 tenant. It is also important to account for the fact that Azure Container Instances does not yet support versions of containers that offer a full Local Configuration Manager, which therefore prevents us from using this as a potential option.

### Azure DevOPS Monitoring Pipelines
This option involves creating one or multiple Azure DevOPS Release pipelines that will remotely validate the compliance of your Microsoft 365 tenant and schedule them on a regular interval. This approach is explained in more details at [Monitor the Compliance of your Microsoft 365 Configuration with Azure DevOPS and DSC](http://nikcharlebois.com/monitor-the-compliance-of-your-office-365-configuration-with-azure-devops-and-dsc/).

**Pros**:
This approach is very low-cost compare to some of the other options discussed above, and integrated best if you are already leveraging Azure DevOPS to manage your entire configuraton-as-code life cycle. You can control the frequency at which the Release pipeline is scheduled for execution, and can manage notifications in the case where a configuration drift is detected. It also makes it very easy to scale performance or monitor multiple tenants for compliance.

**Cons**:
Azure DevOPS requires you to login to your project's portal on a regular basis in order to keep these schedules pipelines active. This could prove to be an issue for organizations that wish to write their configuration once and ensure continuous monitoring over time without making any changes to their environment.

![ReverseDSC for Microsoft365DSC](https://i1.wp.com/nikcharlebois.com/wp-content/uploads/2019/07/extract.jpg)
## Extract Configuration from Existing Tenants
Microsoft365DSC is the very first PowerShell project that natively supports ReverseDSC. This means that by simply installing the module, you are able to leverage ReverseDSC to extract the entire configuration of any existing tenants. The module exposes a cmdlet called **Export-M365DSCConfiguration** which launches a Graphical User Interface (GUI) that allows you to pick and choose what configuration components you wish to extract in a granular fashion.
![Microsoft365DSC Export GUI](https://i0.wp.com/nikcharlebois.com/wp-content/uploads/2019/07/GUI.jpg)
Upon providing credentials for a Global Tenant Admin account, the tool will begin the extraction of the configuration. Once it completes the extraction, it will prompt you to specify a destination directory to store the extracted artefacts. 

The tool will extract several artifacts, including all SharePoint Add-ins and Frameworks packages, the configuration itself, and a metadata file that contains all variables that are specific to your environment. That metadata file (.psd1) abstracts components of you configuration, such as the tenant name, in order to make it as easy as possible for you to replicate those configurations across tenants. As an example, you can extract the configuration from any given tenant using the ReverseDSC functionality, open the extracted .psd1 metadata file, change the tenant's name to a new destination, and apply that new configuration. This allows organizations to keep the configuration of multiple tenants in synchronization with one another.