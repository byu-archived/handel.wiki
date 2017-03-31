# Introduction
This document contains information about the API Gateway service supported in Handel. This Handel service provisions resources such as API Gateway and Lambda to provide a serverless HTTP application.

# Service Limitations
This service will currently only provision an API that serves as a proxy for a single Lambda function. This means all your routing will have to be done inside the Lambda from the passed-in information.

If there is interest, there could be future support for API gateway specified by a Swagger document with some custom extensions that would allow you to tell what resources should be hosted by which lambdas.

# Parameters
This service takes the following parameters:

| Parmeter | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| path_to_code | string | Yes | The path to the directory or artifact where your code resides. |
| environment_variables | map | No | A set of key/value pairs to set as environment variables on your API. |
| routing | map | No | A set of key/value pairs to set as environment variables on your API. |


# Example Handel File
This Handel file shows an API Gateway service being configured:
```yaml

```

# Outputs