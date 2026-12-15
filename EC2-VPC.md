
# EC2VPC


## Resource

```text
EC2VPC
```

### Alternative Resource

> **Warning: Cloud Control API - Alternative Resource**
>
> This resource conflicts with an alternative resource that can be controlled and used via Cloud Control API. If you
> use this alternative resource, please note that any properties listed on this page may not be valid. You will need
> run the tool to determine what properties are available for the alternative resource via the Cloud Control API.
> Please refer to the documentation for [Cloud Control Resources](Config-Cloud-Control) for more information.

```text
AWS::EC2::VPC
```


### DependsOn

> **Important: Experimental Feature**
>
> This resource depends on a resource using the experimental feature. This means that the resource will
> only be deleted if all the resources of a particular type are deleted first or reach a terminal state.

- [EC2Subnet](EC2-Subnet)
- [EC2RouteTable](EC2-Route-Table)
- [EC2DHCPOption](EC2-Dhcp-Option)
- [EC2NetworkACL](EC2-Network-Acl)
- [EC2NetworkInterface](EC2-Network-Interface)
- [EC2InternetGatewayAttachment](EC2-Internet-Gateway-Attachment)
- [EC2VPCEndpoint](EC2-VPC-Endpoint)
- [EC2VPCPeeringConnection](EC2-VPC-Peering-Connection)
- [EC2VPNGateway](EC2-Vpn-Gateway)
- [EC2EgressOnlyInternetGateway](EC2-Egress-Only-Internet-Gateway)

## Deprecated Aliases

> **Warning**
>
> This resource has deprecated aliases associated with it. Deprecated Aliases will be removed in the next major
> release of aws-nuke. Please update your configuration to use the new resource name.

- `EC2Vpc`
