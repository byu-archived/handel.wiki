# Introduction
This page contains information about the specification of the account configuration file used by Handel. This file contains information such as subnet IDs, AMIs, and other information that is required by many of the service deployers. This file is more difficult to create than a Handel file, as it requires knowledge of VPCs, Subnets, Security Groups, and other pieces of information.

The account config file can be created once for an account by someone with more knowledge of this information. This file can then be shared across all application deployments in that account.

# Account Config File Specification
The account config file is a YAML file that must contain the following information:
```yaml
region: <aws region>
vpc_id: <id for vpc in which to deploy compute resources>
public_subnets:
- <id for subnets in which to deploy public resources>
private_subnets:
- <id for subnets in which to deploy private resources>
data_subnets:
- <id for subnets in which to deploy data resources>
ecs_ami: <AMI for the ECS agent>
ssh_bastion_sg: <id for the SSH bastion security group>
```