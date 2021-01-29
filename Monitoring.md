# Monitoring in Detail

## Monitor Tenants for Configuration Drifts
Once a configuration has been applied to a tenant, the machine from which it was pushed becomes what we commonly call a M365DSC agent. This means that while this machine remains active, it will perform regular to assess the tenant against the configuration that was applied, and checks for any configuration drifts.

The component responsible for this check is the PowerShell Desired State Configuration engine, known as the **Local Configuration Manager** (LCM). Every 15 minutes (by default, but is configurable) the LCM executes what we call a consistency checks. A consistency check is effectively the process of making sure that the Microsoft 365 tenant is still configured the way we specified in our Microsoft365DSC configuration file.

By default, when a configuration drift is detected, the agent will simply log a new error in Event Viewer under **Applications and Services Logs > M365DSC** (ApplyAndMonitor). If you are using a Pull Server (DSC Pull Server or Azure Automation Pull Server), DSC will also report back its status to that Pull Server.
<p align="center">
<img width="500" src="media/M365DSCEventViewer.png" alt="M365DSC event log">
</p>

This default behavior can be changed by configuring the Local Configuration Manager (LCM) of the agent. Other behaviors include just apply a new configuration and then do nothing (ApplyOnly) or automatically fixing drifts when they get detected (ApplyAndAutoCorrect). For more information on how to configure the agent's LCM, please refer to the [Configuring the Local Configuration Manager (parameter ConfigurationMode)](https://docs.microsoft.com/en-us/powershell/scripting/dsc/managing-nodes/metaconfig) article.

Several options are available to monitor your Microsoft 365 tenant for configuration drifts:

## 1. Dedicated Agent
***
In this scenario, you organization will dedicate a server (Virtual Machine) to deploying the configuration and runing the consistency checks. Consistency checks by default are performed every 15 minutes with DSC. However, this value known as the Configuration Mode Refresh rate, can be increased to up to every 31 days. It is crucial that this dedicated agent has internet connectivity in order to be able to communicate back to your Microsoft 365 tenant.

### **Pros**:
The advantages of using a dedicated agent is that you can leverage Azure Automation DSC to act as a Pull Server to centrally store the configuration of your tenants. In addition to providing you with a central location to store the configuration for what can be multiple tenants, Azure Automation DSC also provides you with some rich reporting on the compliance of your Office 365 tenants. This provides rich reporting dashboards for your user and makes it easy to identify and report on any configuration drifts across any of your environments.
![Azure Automation DSC Monitoring Microsoft 365 Tenants' Compliance](media/AzureAutomationTenantCompliance.jpg "Azure Automation DSC Monitoring Microsoft 365 Tenants' Compliance")

### **Cons**:
This approach requires you to have an active machine that needs to stayed powered-up, just so that it can act as a middle-man and communicate back to your Microsoft 365 tenants remotely and ensure its compliance. This can add unnecessary complexity to your solution and incur additional costs that may be avoided by using one of the approaches discussed below. It is important to note however that it is still, to this day, the only approach that will let you use Azure Automation DSC.

## 2. Dedicated Container Agent
***
Another very common approach to executing Microsoft365DSC script and ensure continuous monitoring is to use a container as a dedicated agent. This approach requires you to use a container image that offers a version of PowerShell which comes with the Local Configuration Manager. This means that we are not able to use any Core or Nano images to run our agent from. The recommended Container image at this point is to run the agent as a [mcr.microsoft.com/windows:1903](https://hub.docker.com/_/microsoft-windows) docker image.

### **Pros**:
This approach will reduce the overall cost of having a dedicated agent, compared to the dedicated Virtual Machine approach described above. It also allows you to run several agents, either to scale performance or to manage multiple tenants, on the same container host.

### **Cons**:
Although you can run multiple agents at a lower cost using this approach, you still need a container host to exists somewhere which can add complexity to the solution, especially if you are not looking at scaling up performance or monitoring more than 1 tenant. It is also important to account for the fact that Azure Container Instances does not yet support versions of containers that offer a full Local Configuration Manager, which therefore prevents us from using this as a potential option.

## 3. Azure DevOPS Monitoring Pipelines
***
This option involves creating one or multiple Azure DevOPS Release pipelines that will remotely validate the compliance of your Microsoft 365 tenant and schedule them on a regular interval. This approach is explained in more details at [Monitor the Compliance of your Microsoft 365 Configuration with Azure DevOPS and DSC](http://nikcharlebois.com/monitor-the-compliance-of-your-office-365-configuration-with-azure-devops-and-dsc/).

### **Pros**:
This approach is very low-cost compare to some of the other options discussed above, and integrated best if you are already leveraging Azure DevOPS to manage your entire configuraton-as-code life cycle. You can control the frequency at which the Release pipeline is scheduled for execution, and can manage notifications in the case where a configuration drift is detected. It also makes it very easy to scale performance or monitor multiple tenants for compliance.

### **Cons**:
Azure DevOPS requires you to login to your project's portal on a regular basis in order to keep these schedules pipelines active. This could prove to be an issue for organizations that wish to write their configuration once and ensure continuous monitoring over time without making any changes to their environment.
