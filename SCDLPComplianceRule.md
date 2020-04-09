# SCDLPComplianceRule

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **name** | Required | String | Name of the Sensitive Information Content ||
| **id** | Write | String | Id of the Sensitive Information Content ||
| **maxconfidence** | Write | String | Maximum Confidence level value for the Sensitive Information ||
| **minconfidence** | Write | String | Minimum Confidence level value for the Sensitive Information ||
| **classifiertype** | Write | String | Type of Classifier value for the Sensitive Information ||
| **mincount** | Write | String | Minimum Count value for the Sensitive Information ||
| **maxcount** | Write | String | Maximum Count value for the Sensitive Information ||
| **Name** | Key | String | Name of the Rule. ||
| **Policy** | Required | String | Name of the associated DLP Compliance Policy. ||
| **AccessScope** | Write | StringArray[] | The AccessScope parameter specifies a condition for the DLP rule that's based on the access scope of the content. The rule is applied to content that matches the specified access scope. |InOrganization, NotInOrganization, None|
| **BlockAccess** | Write | Boolean | The BlockAccess parameter specifies an action for the DLP rule that blocks access to the source item when the conditions of the rule are met. $true: Blocks further access to the source item that matched the rule. The owner, author, and site owner can still access the item. $false: Allows access to the source item that matched the rule. This is the default value. ||
| **BlockAccessScope** | Write | String | The BlockAccessScope parameter specifies the scope of the block access action. |All, PerUser|
| **Comment** | Write | String | The Comment parameter specifies an optional comment. If you specify a value that contains spaces, enclose the value in quotation marks. ||
| **ContentContainsSensitiveInformation** | Write | InstanceArray[] | The ContentContainsSensitiveInformation parameter specifies a condition for the rule that's based on a sensitive information type match in content. The rule is applied to content that contains the specified sensitive information type. ||
| **ContentPropertyContainsWords** | Write | StringArray[] | The ContentPropertyContainsWords parameter specifies a condition for the DLP rule that's based on a property match in content. The rule is applied to content that contains the specified property. ||
| **Disabled** | Write | Boolean | The Disabled parameter specifies whether the DLP rule is disabled. ||
| **GenerateAlert** | Write | StringArray[] | The GenerateAlert parameter specifies an action for the DLP rule that notifies the specified users when the conditions of the rule are met. ||
| **GenerateIncidentReport** | Write | StringArray[] | The GenerateIncidentReport parameter specifies an action for the DLP rule that sends an incident report to the specified users when the conditions of the rule are met. ||
| **IncidentReportContent** | Write | StringArray[] | The IncidentReportContent parameter specifies the content to include in the report when you use the GenerateIncidentReport parameter. |All, Default, DetectionDetails, Detections, DocumentAuthor, DocumentLastModifier, MatchedItem, OriginalContent, RulesMatched, Service, Severity, Title|
| **NotifyAllowOverride** | Write | StringArray[] | The NotifyAllowOverride parameter specifies the notification override options when the conditions of the rule are met. |FalsePositive, WithoutJustification, WithJustification|
| **NotifyEmailCustomText** | Write | String | The NotifyEmailCustomText parameter specifies the custom text in the email notification message that's sent to recipients when the conditions of the rule are met. ||
| **NotifyPolicyTipCustomText** | Write | String | The NotifyPolicyTipCustomText parameter specifies the custom text in the Policy Tip notification message that's shown to recipients when the conditions of the rule are met. The maximum length is 256 characters. HTML tags and tokens (variables) aren't supported. ||
| **NotifyUser** | Write | StringArray[] | The NotifyUser parameter specifies an action for the DLP rule that notifies the specified users when the conditions of the rule are met. ||
| **ReportSeverityLevel** | Write | String | The ReportSeverityLevel parameter specifies the severity level of the incident report for content detections based on the rule. |Low, Medium, High, None|
| **RuleErrorAction** | Write | String | The RuleErrorAction parameter specifies what to do if an error is encountered during the evaluation of the rule. |Ignore, RetryThenBlock|
| **Ensure** | Write | String | Specify if this rule should exist or not. |Present, Absent|
| **GlobalAdminAccount** | Required | PSCredential | Credentials of the Exchange Global Admin ||

# SCDLPComplianceRule

### Description

This resource configures a Data Loss Prevention Compliance
Rule in Security and Compliance Center.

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
        SCDLPComplianceRule Rule
        {
            Name               = "MyRule"
            Policy             = "MyPolicy"
            Comment            = "Test Rule"
            Ensure             = "Present"
            GlobalAdminAccount = $credsGlobalAdmin
        }
    }
}
```

