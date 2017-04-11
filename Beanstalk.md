# Introduction
This document contains information about the Beanstalk service supported in Handel. This Handel service provisions an Elastic Beanstalk application, which consists of an auto-scaling group fronted by an Elastic Load Balancer.

# Parameters
| Parameter | Type | Required | Default | Description |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| path_to_code | string | Yes | | The location of your code to upload to Beanstalk. This can be a directory (which will be zipped up) or a single file (such as a deployable Java WAR file) |
| solution_stack | string | Yes | | The ElasticBeanstalk solution stack you wish to use. This determines what AMI your application runs on. |

# Example Handel File
```yaml
version: 1

name: my-s3-bucket

environments:
  dev:
    webapp:
      type: beanstalk
```

# Consuming this service
This service is not consumable by any other service, so you can't reference it in your dependencies for another service.