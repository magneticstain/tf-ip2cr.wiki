# Introduction
This guide will help outline all of the basics that you need to start generating test resources for IP-2-CloudResource.

# Basic Usage
See [the Usage section of the README](https://github.com/magneticstain/tf-ip2cr#usage) for instructions on how to configure tf-ip2cr and start generating resources.

# Re-configuring TF Backend
Sometimes (usually when you switch target AWS accounts) Terraform requires you to reconfigure the backend in order to plan and apply changes. Here is the command to do that for tf-ip2cr, for easy reference:

```bash
terraform init -backend-config=./backend.tfvars -reconfigure
```

# Handy Commands

## Requirements/Notes

1. You must have [jq](https://jqlang.github.io/jq/) installed
2. You must have your local cloud API environment configured correctly
    1. [AWS](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
3. Depending on your setup, you may have to add or remove parameters to the listed commands

## AWS

### FQDNs

#### Get CloudFront Distribution FQDN

```bash
aws cloudfront list-distributions | jq -r '.DistributionList.Items[].DomainName'
```

#### ELBv1

##### Get Classic Load Balancer FQDN

```bash
aws elb describe-load-balancers | jq -r '.LoadBalancerDescriptions[].DNSName'
```

#### ELBv2

##### Get Load Balancer FQDN

```bash
aws elbv2 describe-load-balancers | jq -r '.LoadBalancers[].DNSName'
```

### IP Addresses

#### Get EC2 IP Addresses

##### IPv4

```bash
aws ec2 describe-instances | jq -r '.Reservations[].Instances[].PublicIpAddress'
```

##### IPv6

```bash
aws ec2 describe-instances | jq -r '.Reservations[].Instances[].NetworkInterfaces[].Ipv6Addresses[].Ipv6Address'
```

### Resource IDs

#### List All VPCs

```bash
aws ec2 describe-vpcs | jq -r '.Vpcs[].VpcId' | sort
```

#### List All Subnets In VPC

```bash
aws ec2 describe-subnets | jq -r '.Subnets[] | "\(.AvailabilityZone) - \(.SubnetId)"' | sort
```
