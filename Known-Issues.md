This article describes all known issues with Microsoft365DSC

## Overview

- [SharePoint Online resources can throw Internet Explorer error message](#sharepoint-online-resources-can-throw-internet-explorer-error-message)
- [Export-M365DSCConfiguration hangs when using GUI to export SharePoint Online and OneDrive resources](#export-m365dscconfiguration-hangs-when-using-gui-to-export-sharepoint-online-and-onedrive-resources)

## SharePoint Online resources can throw Internet Explorer error message

### Issue

All resources that use the PnP module (all SharePoint Online resources) can throw the following error:
> Error with "Test TargetResource" does not run. Error message: "The response content cannot be parsed because the Internet Explorer module is not available, or the configuration is displayed the first time you start Internet explorer. Apply -usebasicparsing and try again."

This issue is caused by the fact that Invoke-WebRequest is used somewhere, but the user that the LCM is using hasn't ran Internet Explorer once.

### Solution

You can disable the Internet Explorer First Run Experience for all users on the server by running the following script:
```PowerShell
$IEFirstRunRegPath = "HKLM:\SOFTWARE\Policies\Microsoft\Internet Explorer\Main"
$IEFirstRunValueName = "DisableFirstRunCustomize"
$IEFirstRunValue = 1
new-item -Path $IEFirstRunRegPath -force | Out-Null
New-ItemProperty -Path $IEFirstRunRegPath -Name $IEFirstRunValueName -Value $IEFirstRunValue -PropertyType DWORD -Force | Out-Null
```

We are looking at implementing a more perminent solution for this issue.

## Export-M365DSCConfiguration hangs when using GUI to export SharePoint Online and OneDrive resources

### Issue

When you are using the GUI to export the Microsoft 365 configuration of SharePoint Online and/or OneDrive components, you will notice that the export will hang when processing these components. This is caused by an issue recently introduced in the PnP.Core module.

### Solution

The only way around this is to run the Export in Quiet mode. As soon as you start the export, the cmdlet to run equivalent in Quiet mode is displayed on the screen. You can best stop the export, copy this command and run it directly from the console.

We are investigating solutions to resolve this issue.
