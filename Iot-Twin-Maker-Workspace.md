
# IoTTwinMakerWorkspace


## Resource

```text
IoTTwinMakerWorkspace
```

## Properties


- `ID`: No Description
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

### DependsOn

> **Important: Experimental Feature**
>
> This resource depends on a resource using the experimental feature. This means that the resource will
> only be deleted if all the resources of a particular type are deleted first or reach a terminal state.

- [IoTTwinMakerComponentType](https://ding-ding-projects.github.io/material-aws-nuke/docs/resources/io-ttwin-maker-component-type/)
- [IoTTwinMakerEntity](https://ding-ding-projects.github.io/material-aws-nuke/docs/resources/io-ttwin-maker-entity/)
- [IoTTwinMakerScene](https://ding-ding-projects.github.io/material-aws-nuke/docs/resources/io-ttwin-maker-scene/)
- [IoTTwinMakerSyncJob](https://ding-ding-projects.github.io/material-aws-nuke/docs/resources/io-ttwin-maker-sync-job/)
