# Introduction
This page contains information about adding a new service to Handel.

# A word on Handel services
Handel services do not need to map 1:1 to AWS services. The guidance is that Handel services should provide useful functionality for users with a minimum of configuration on their part. This means that often a Handel service will actually configure and deploy multiple AWS services. 

As an example, an "ECS" Handel service would probably contain quite a few resources:
* ECS Cluster
* ECS Service
* Auto-Scale Group
* Launch Configuration
* ALB
* ALB Listener
* ALB Target Group
* Security Groups

You may feel free to create Handel services that are a useful aggregation of multiple AWS services. You may also create Handel services that only contain a single AWS service.

# Creating a new service
To create a new Handel service, you must do the following:

First, create a new directory in the [lib/services](https://github.com/byu-oit-appdev/handel/tree/master/lib/services) directory. This new directory should named as your Handel service name (i.e. the 'ecs' service needs to live in a directory in lib/services/ecs).

Next, in that directory, create an 'index.js' file. This Javascript module must implement the [[Service Deployer Contract]]
