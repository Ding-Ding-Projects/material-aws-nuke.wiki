
# CloudFormationStack


## Resource

```text
CloudFormationStack
```

## Properties


- `CreationTime`: No Description
- `LastUpdatedTime`: No Description
- `Name`: No Description
- `Status`: No Description
- `tag:<key>:`: This resource has tags with property `Tags`. These are key/value pairs that are
	added as their own property with the prefix of `tag:` (e.g. [tag:example: "value"]) 

> **Note: Using Properties**
>
> Properties are what [Filters](Config-Filtering) are written against in your configuration. You use the property
> names to write filters for what you want to **keep** and omit from the nuke process.

### String Property

The string representation of a resource is generally the value of the Name, ID or ARN field of the resource. Not all
resources support properties. To write a filter against the string representation, simply omit the `property` field in
the filter.

The string value is always what is used in the output of the log format when a resource is identified.

## Settings

- `DisableDeletionProtection`
- `CreateRoleToDeleteStack`
- `UseCurrentRoleToDeleteStack`


### DisableDeletionProtection

> **Note**
>
> There is currently no description for this setting. Often times settings are fairly self-explanatory. However, we
> are working on adding descriptions for all settings.

```text
DisableDeletionProtection
```


### CreateRoleToDeleteStack

> **Note**
>
> There is currently no description for this setting. Often times settings are fairly self-explanatory. However, we
> are working on adding descriptions for all settings.

```text
CreateRoleToDeleteStack
```


### UseCurrentRoleToDeleteStack

> **Note**
>
> There is currently no description for this setting. Often times settings are fairly self-explanatory. However, we
> are working on adding descriptions for all settings.

```text
UseCurrentRoleToDeleteStack
```
