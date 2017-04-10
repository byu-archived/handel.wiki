# Introduction
This page contains information about using the EFS (Elastic File System) service in Handel. This service provides an EFS mount for use by other compute services such as ElasticBeanstalk and ECS.

# Parameters
| Parameter | Type | Required | Default | Description |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| performance_mode | String | No | general_purpose | What kind of performance for the EFS mount. Allowed values: general_purpose, max_io |

# Example Handel File
Todo: Convert to Table
```yaml
version: 1

name: my-efs-app

environments:
  dev:
    webapp:
      type: efs
      performance_mode: general_purpose
```

# Updates
This EFS service does not support updates since the AWS EFS service does not allow for updating mounts once created.

# Consuming this service
TODO