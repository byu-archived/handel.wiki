# Introduction
This document contains information about the Lambda service supported in Handel. This Handel service provisions an Lambda function. You can reference this function in other services as an event consumer, which will invoke the function when events occur.

# Service Limitations
The following Lambda features are not currently supported in this service:
* Running Lambdas inside VPCs. 
* Encrypting environment variables with KMS keys

# Parameters
| Parameter | Type | Required | Default | Description |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| path_to_code | string | Yes | | The location of your code to upload to Beanstalk. This can be a directory (which will be zipped up) or a single file (such as a deployable Java WAR file) |

# Example Handel File
```yaml
version: 1

name: my-lambda

environments:
  dev:
    webapp:
      type: lambda
      path_to_code: .
```

# Consuming this service
This service is not consumable by any other service, so you can't reference it in your dependencies for another service.