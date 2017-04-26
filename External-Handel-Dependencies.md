# Introduction
Handel allows you to wire up [service dependencies](https://github.com/byu-oit-appdev/handel/wiki/Service-Dependencies) inside your Handel file. In most cases, this works fine because your entire application often lives inside a single source code repository.

In some cases, however, you are writing an application that depends on services owned by another team. For example, many teams use SQS queues to communicate between internal applications. In this case, you often find yourself in situations where you want to depend on an SQS queue that lives in another Handel file in a different repository.

For these use cases, Handel supports specifying external service dependencies on these other services that you don't own.

# External Dependencies Format
In an application with dependencies in the same Handel file, the dependency information you provide is just the name of the service you wish to depend on:
```
...
environments:
  dev:
    webapp:
      type: beanstalk
      ...
      dependencies:
      - topic
    topic:
      type: sns
...
```
For external dependencies, you need to provide some more information that tells Handel exactly where the service can be located. The syntax for an external reference is of the following form:
```
https://<your.domain>/<path_to>/handel.yml#appName=<handelAppName>&environmentName=<handelEnvironmentName>&serviceName=<handelServiceToConsume>
```
In the above syntax, you must provide a valid HTTPS link to your Handel file, and you must additionally tack on hash parameters to provide three pieces of information:
* The application name inside the Handel file you're referencing
* The environment name where the service you're referencing lives.
* The service name of the service in the environment you want to consume.

Handel uses this extra information to obtain information on the deployed service once it has obtained the external Handel file.

# External Dependencies Limitations
When you are creating an application with multiple services that all live in the same Handel file, Handel can order the actions of the deploy such that all services are wired up in the proper order. For example, when Handel goes to deploy a Beanstalk service that depends on an EFS mount, it can do so knowing that all prior security groups have been set up correctly in a previous phase of deployment. 

When you use external service dependencies, things become a bit more complicated. Handel no longer controls the entire lifecycle of deployment, because the Handel file you are referencing lives in a different repository and likely has its own deployment pipeline.

To account for this lack of control, using external references requires that you follow a very specific order of deploying and wiring these services together. Using any other order of steps will likely fail. See each of the two sections below for information about the required deploy order.

# Specifying External Dependencies
To specify external dependencies, you must follow this exact order when initially setting up the external references:
### 1. Deploy the external application that contains the desired service dependency
For example, deploy an SQS queue that will be consumed by an external dependency in your application:
```
version: 1

name: external-dependency

environments:
  dev:
    queue:
      type: sqs
```


### 2. Deploy the consuming application that is referencing the external service
For example, deploy a Beanstalk application that will consume the external SQS queue:
```
version: 1

name: my-app

environments:
  dev:
    webapp:
      type: beanstalk
      path_to_code: .
      solution_stack: 64bit Amazon Linux 2016.09 v4.0.1 running Node.js
```

### 3. Add an explicit allow in the service dependency that allows it to be consumed externally and re-deploy the application
Note the example below the *external_dependent_services* has been added.
```
version: 1

name: external-dependency

environments:
  dev:
    queue:
      type: sqs
      external_dependent_services: # Explicit allow for other apps to consume me
      - https://raw.githubusercontent.com/byu-oit-appdev/myrepo/master/handel.yml#appName=my-app&environmentName=dev&serviceName=webapp

```


### 4. Add an external dependency in the service to consume the external service and re-deploy the application.
Note the example below the *dependencies* with the external reference has been added.
```
version: 1

name: my-app

environments:
  dev:
    webapp:
      type: beanstalk
      path_to_code: .
      solution_stack: 64bit Amazon Linux 2016.09 v4.0.1 running Node.js
      dependencies:
      - https://raw.githubusercontent.com/byu-oit-appdev/externalrepo/master/handel.yml#appName=external-dependency&environmentName=dev&serviceName=queue
```