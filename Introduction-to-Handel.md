IN PROGRESS
# What is Handel?
Handel is a library that will help you deploy your application to AWS. Configuring automated provisioning and deployment for your applications in AWS can be very difficult and time-consuming. Handel does as much of the fiddly details of your deployment as it can so that you can focus on just configuring the services you want to use.

As an example, if you want to use the EC2 Container Service (ECS) to run an application, you'll probably need to set up and configure the following resources:
* ECS Cluster
* Auto-Scaling Group
* Launch Configuration
* ECS Service
* Application Load Balancer (ALB)
* ALB Target Group
* ALB Listener

Once you've got those configured, you'll need to wire them together securely with IAM roles and EC2 security groups. Doing this securely can be even more difficult than creating the services listed above.

Once you've got all that configured, you then have to integrate other AWS services in with ECS that your application will use. For example, if you use DynamoDB then you'll have to figure out how to deploy that, and then how to securely wire it into your ECS service with IAM roles. If you want to use EFS to store data across your containers, you'll need to figure out how to deploy that, and then how to securely wire it into your ECS service with EC2 security groups.

All this contributes to an extremely steep learning curve when you want to go create a CloudFormation template that will securely deploy your application and the services it depends on.

# How is Handel different than other deployment mechanisms?
Handel is an abstraction on top of CloudFormation. It provides a much simpler interface to create services. We have already gone to the trouble to figure out how to deploy a service using CloudFormation, and have embedded those smarts in Handel. 

Handel provides the following benefits over vanilla CloudFormation:
* Much simpler interface to deploying an application.
* Default conventions for many parameters in services. You don't need to know how to tweak every knob before you can start using a service.
* Services are securely wired together for you with EC2 security groups.
* Services are securely wired together with IAM roles.
* Your application is injected with environment variables at run-time providing you with information about the location and configuration of your consumed services.

# What services are supported?
Handel does not support all AWS services. See the [[Supported Services]] for information on which services you can use with Handel.

# Handel File

# Deploying an application using Handel
TODO - Step-by-step tutorial on using Handel

# How do I use Handel?
Handel is a Node.js library that has a CLI wrapper. You can install it to your local machine with the following command:
```bash
# You might need to run this with administrator privileges depending on where your Node is installed.
npm install -g handel 
```

You can use this library in a variety of places. You can just run it from your machine, or you can integrate it into a Continuous Delivery pipeline of your choice. For an easy way to integrate it in an AWS CodePipeline, see the [handel-codepipeline](https://github.com/byu-oit-appdev/handel-codepipeline) library.

To run the library from the command line, you'll need to execute it with the following parameters:

| Parmeter | Value |
| ------------- | ------------- |
| --environments-to-deploy  | The comma-separated list of environments from your Handel file to deploy  |
| --account-config-file  | The path to the Handel account configuration file. This file provides configuration information to Handel about the configuration of your account.  |
| --handel-file  | The path to your Handel file (see the Handel File section for information on the Handel file)  |
| --deploy-version  | An arbitrary string describing what version you are deploying ('v1', '1.0', '<sha1Hash>', etc.). This is used by Handel for some AWS services that require versions when deploying |


Here is an example invocation of the Handel library with the required parameters
```
handel --environments-to-deploy dev,stage --account-config-file ~/.handel/account-config.yml --handel-file ./handel.yml --deploy-version 1
```

# Next steps
Now that you know a bit about Handel, you can dive into the documentation