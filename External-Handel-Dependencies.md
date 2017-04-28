# Introduction
Handel allows you to wire up [service dependencies](https://github.com/byu-oit-appdev/handel/wiki/Service-Dependencies) inside your Handel file. In most cases, this works fine because your entire application often lives inside a single source code repository.

In some cases, however, you are writing an application that depends on services owned by another team. For example, many teams use SQS queues to communicate between internal applications. In this case, you often find yourself in situations where you want to depend on an SQS queue that lives in another Handel file in a different repository.

For these use cases, Handel supports specifying external service dependencies on these other services that you don't own.

# External Dependencies Format
In an application with dependencies in the same Handel file, the dependency information you provide is just the name of the service you wish to depend on:
```yaml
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

# Dependencies Deploy Order
When you are creating an application with multiple services that all live in the same Handel file, Handel can order the actions of the deploy such that all services are wired up in the proper order. When you use external service dependencies, things become more complicated. Once you are using external references, Handel no longer controls the entire lifecycle of deployment, because the Handel file you are referencing lives in a different repository and likely has its own deployment pipeline.

To account for this lack of control, using external references requires that you follow a very specific order of deploying and wiring these services together. Using any other order of steps will likely fail.

When using external references, use exactly this order to initially wire up the services:
1. Deploy the external application that contains the service on which you want to depend.
2. Deploy the consuming application that will consume the external service. Do not add a dependency on the external service yet.
3. Add an explicit allow in the service dependency that allows it to be consumed externally. Re-deploy the external application.
4. Add an external dependency on the external service in the consuming application. Re-deploy the application.

After doing these four steps, your external dependency will be wired up correctly. See the section below for an example of adding an external service dependency.

# External Service Dependency Example
This section shows an example of following the series of steps in the section above. *You must follow these steps in the order specified*.

### 1. Deploy the external application
In this example, we have an SQS queue in an external service that our service will depend on.
```yaml
version: 1

name: external-dependency

environments:
  dev:
    queue:
      type: sqs
```

### 2. Deploy the consuming application
In this example, we have a Beanstalk service that will depend on the external SQS queue.
```yaml
version: 1

name: my-app

environments:
  dev:
    webapp:
      type: beanstalk
      path_to_code: .
      solution_stack: 64bit Amazon Linux 2016.09 v4.0.1 running Node.js
```
*Note that the above configuration does not yet add an external dependency. That must come later.* 

### 3. Add an explicit allow in the consumed service
```yaml
version: 1

name: external-dependency

environments:
  dev:
    queue:
      type: sqs
      external_dependent_services: # Explicit allow for other apps to consume me
      - https://raw.githubusercontent.com/byu-oit-appdev/myrepo/master/handel.yml#appName=my-app&environmentName=dev&serviceName=webapp
```
Note in the example above the *external_dependent_services* has been added.

### 4. Add an external dependency in the consuming service.
```yaml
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
Note in the example above the *dependencies* has been added with the external reference.