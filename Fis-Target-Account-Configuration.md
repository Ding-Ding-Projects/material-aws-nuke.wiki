
# FISTargetAccountConfiguration


## Resource

```text
FISTargetAccountConfiguration
```

### Alternative Resource

> **Warning: Cloud Control API - Alternative Resource**
>
> This resource conflicts with an alternative resource that can be controlled and used via Cloud Control API. If you
> use this alternative resource, please note that any properties listed on this page may not be valid. You will need
> run the tool to determine what properties are available for the alternative resource via the Cloud Control API.
> Please refer to the documentation for [Cloud Control Resources](Config-Cloud-Control) for more information.

```text
AWS::FIS::TargetAccountConfiguration
```
## Properties


- `AccountID`: The AWS account ID of the target account
- `Description`: The description of the target account configuration
- `ExperimentTemplateID`: The ID of the experiment template
- `RoleARN`: The ARN of the IAM role for the target account

> **Note: Using Properties**
>
> Properties are what [Filters](Config-Filtering) are written against in your configuration. You use the property
> names to write filters for what you want to **keep** and omit from the nuke process.

### String Property

The string representation of a resource is generally the value of the Name, ID or ARN field of the resource. Not all
resources support properties. To write a filter against the string representation, simply omit the `property` field in
the filter.

The string value is always what is used in the output of the log format when a resource is identified.
