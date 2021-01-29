# Exporting in Detail

## Extracting Configuration from an Existing Microsoft 365 Tenant
The moment you install the Microsoft365DSC module onto a machine, a new PowerShell cmdlet, Export-M365DSCConfiguration is made available. When running the Export-M365DSCConfiguration command, a graphical interface will be launched to allow you to choose which configuration you want to extract. When providing the login credentials, a Tenant Admin must be used otherwise you will not be able to extract the configuration of the tenant. Extracting the configuration out of an existing tenant is often refered to taking a "Configuration Snapshot.

The Export-M365DSCConfiguration cmdlet exposes several parameters to help you customize the extraction experience. The following table lists all the parameters available:

| Parameter Name | Type   | Description | Description |
| -------------- | ------ | ----------- | ------------|
| **-Quiet**         | Switch | Use this switch to indicate that you wish to do an unattended extraction. When this switch is specified, the Graphical User Interface which lets you select the components to extract will not be displayed. | ```Export-O365Configuration -Quiet``` |
| **-GlobalAdminAccount** | PSCredential | This parameter is to be used in conjonction with the **-Quiet** paremeter. It specified the admin credentials to use to perform the configuration's extraction. If you omit this parameter, the user will be prompted to provide credentials before executing the extraction. Specifying this parameter without the -Quiet parameter will not have any effect. | `Export-M365DSCConfiguration -Quiet -GlobalAdminAccount $creds` |
| **-ComponentsToExtract** | String Array | The **-ComponentsToExtract** parameter allows you to specify a granular list of components you wish to extract. The components need to be listed by their associated resource name. For a complete list of all resources supported, please refer to the List of Resources wiki pages on our GitHub repository. | ```Export-M365DSCConfiguration -Quiet -ComponentsToExtract @("EXOMailboxSettings", "TEAMSCallingPolicy", "SCDLPComplianceRule")``` |
| **-Workloads** | String Array | The **-Workloads** parameter allows you to specify a list of workloads you wish to extract ALL components from. Accepted valus are:<br>- **EXO** - For Exchange Online<br>- **O365** - For Office 365 administrative components<br>- **OD** - For OneDrive<br>- **PP** - For Power Platform<br>- **SC** - For Security and Compliance<br>- **SPO** - For SharePoint Online<br>- **TEAMS** - For Teams | ```Export-M365DSCConfiguration -Quiet -Workloads @("TEAMS", "SPO")``` |
| **-FileName** | String | Specifies the name of the extracted .ps1 configuration file. If the **-Path** is not specified along with the -FileName parameter, the file will be created in the current folder where the extraction process was triggered from. If omitted, the default name will be M365TenantConfig.ps1. | ```Export-M365DSCConfiguration -Quiet -FileName "MyTenantExtract.ps1"``` |
| **-Path** | String | Specifies the location where the extracted .ps1 configuration file will be located. If omitted, the file will be created in the current folder where the extraction process was triggered from. | ```Export-M365DSCConfiguration -Quiet -Path "C:\DSCExtracts\"``` |
| **-ConfigurationName** | String | Specifies the name of the configuration inside the extracted file. If omitted, the dafault value will be **M365TenantConfig**. This represents the actual name given to the Configuration object inside the .ps1 file extracted, and by default will always be the name of the compiled configuration folder. | ```Export-M365DSCConfiguration -Quiet -ConfigurationName "MyTenantConfig"``` |
| **-MaxProcesses** | Number (integer) | Certain resources support parallelism to help speed up their extraction processes. Resources such as TeamsUser, SPOPropertyBag and SPOUserProfileProperty split up the extraction process over multiple parallel threads. By default, Microsoft365DSC will attempt to create up to 16 parallel threads. By specifying this parameter, you can control the maximum number of parallel threads these resources will spin off. Note that,as an example, if you speficy a value of 20 and that there are only 12 instances of a given resources, that only 12 threads will be spun off. | ```Export-M365DSCConfiguration -Quiet -MaxProcesses 12```

The unattended extraction will extract the SPO sites, Hub sites which cannot be done using the graphical interface shown below:

<p align="center">
<img align="center" width="500" src="media\ExportUI.png" alt="Microsoft365DSC Extraction Graphical User Interface">
</p>

When using the Graphical Interface, you will need to enter in the Tenant Admin credentials and click "**Start Extraction**" to capture the configurations for that tenant.

Specific workload configurations can be checked by selecting the checkbox beside each section.

**NOTE:** This tool fully supports Multi Factor Authentication (MFA) when extracting the configuration. The tool does not support MFA when pushing a configuration to a target tenant.

To get a full list of all components support by Microsoft365DSC, please refer to our [Resources List](Resources-List.md) on our GitHub repository.

Once the extraction completes it will prompt you to enter in a file location where the extractions will be stored. If the path entered does not exist, the tool will create it. The following files with the extracted data will be placed in the file location specified:

- **ConfigurationData.psd1**: Contains information about the tenant, and lets you abstract additional values in your configuration (advanced topic).
- **M365TenantConfig.ps1**: File that represents the configuration of the tenant. This file has the information that was extracted.