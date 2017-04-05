# Supported Services
This section contains information on the various services supported by Handel. Note that these services are not a 1:1 mapping to AWS services; many of these services compose multiple AWS services into a more user-friendly package for common tasks.

# Currently Supported Services List
* [[API Gateway]]
* [[DynamoDB]]
* [[ECS (Elastic Container Service)]]
* [[EFS (Elastic File System)]]
* [[S3]]

# Where is Lambda?
You may note there is no Lambda services listed in the supported services list. Lambda functions are ephemeral and come into existence when they are invoked. In order to be useful, they are most likely invoked by other services when events are raised. Example services that invoke Lambdas include API Gateway, SNS, S3, etc.

Instead of providing a Lambda service, the other services that integrate with Lambda will provide the configuration of the Lambda function. For example, if you want a Lambda to listen to S3 events, look in the S3 service documentation for information about how to configure Lambda events.