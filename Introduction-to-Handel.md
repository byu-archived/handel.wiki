IN PROGRESS
TODO - Explain why this over manual creation, CloudFormation, Terraform, Apache Brooklyn, etc.
Valuable reasons this approach is nice
    -Automated creation keeps free from manual mistakes
    -Free inter-dependency security (security groups, IAM roles)
    -Free application wiring (service location)
    -Opinionated way of doing things (convention over configuration for tagging, etc.)
    -Quick configuration for services, faster than writing CloudFormation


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

# Next steps
Now that you know a bit about Handel, you can dive into the documentation