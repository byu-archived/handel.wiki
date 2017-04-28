# Consuming Dependencies
When you specify a dependency on a service, that service is auto-wired to your application. Any IAM permissions or security groups are taken care of for you.

In addition to this security wiring, Handel will inject environment variables into the consuming service for each service that it depends on. These variables provide information about the created service that tell you information such as where to find the service and how to communicate with it. 

In the above example, Handel will inject information such as the SQS Queue URL into the Beanstalk service as an environment variable.

### Environment Variable Prefix
Every environment variable injected by Handel for service dependencies has a common prefix in the environment variable name. 

This URL prefix is defined with the following structure:
```
<service_type>_<app_name>_<environment_name>_<service_name>
```
These values come from the service dependency in your Handel file. In the above example, the referencing Beanstalk application would need to use the following values in that prefix:
```
service_type = "sqs"
app_name = "beanstalk-example"
environment_name = "dev"
service_name = "queue"
```

Note: All Handel injected environment variables will be all upper-cased, with dashes converted to underscores. In the above example, the Beanstalk application would need to use the following prefix for the SQS queue:
```
SQS_BEANSTALK_EXAMPLE_DEV_QUEUE 
```
Note that everything in the above prefix is upper-cased, and the app name "beanstalk-example" has been converted to to use underscores instead of dashes