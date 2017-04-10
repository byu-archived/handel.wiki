# Introduction
This page contains information about the ECS service supported in Handel. This Handel service provisions your application code as an ECS Service, with included supporting infrastructure such as load balancers and auto-scaling groups.

# Service Limitations
This service currently uses a model of one ECS service per ECS cluster. It does not support the model of one large cluster with multiple services running on it.

This service also not not currently support the following ECS task features:
* User-specified volumes from the EC2 host. You can specify services such as EFS that will mount a volume in your container for you, however.
* Extra networking items such as manually specifying DNS Servers, DNS Search Domains, and extra hosts in the /etc/hosts file
* Task definition options such as specifying an entry point, command, or working directory. These options are available in your Dockerfile and can be specified there.

# Parameters
TODO - Convert this to table.
ECS is not fully supported yet. Many parameters are not supported yet.

| Parameter | Type | Required | Default | Description |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| bucket_name | string | Yes | | The name of the bucket to create. This name must be globally unique across all AWS accounts, so 'myBucket' will likely be taken. :) |
| versioning | string | No | suspend | Whether to enable versioning on the bucket. Allowed values: 'enabled', 'disabled' |

# Example Handel File
This Handel file shows an ECS service being configured:
```yaml
version: 1

name: my-ecs-app

environments:
  dev:
    webapp:
      type: ecs
      key_name: some_ssh_keypair
      max_mb: 256
      min_instances: 1
      max_instances: 1
      port_mappings:
      - 5000
      environment_variables:
        MY_TEST_ENV: my_test_value
```

# Consuming this service
This service is not consumable by any other service, so you can't reference it in your dependencies for another service.