# Introduction
This page contains information about the design of the Handel library.

# Service Deployments
Services are deployed from a declarative specification file called handel.yml. 
This file specifies the way for each service to be deployed, as well as how they 
depend on each other. This dependency information provides information to wire 
together the services.

# Service Deployment Ordering
Services are deployed in parallel wherever possible. Some services in the deployment 
specification depend on other services, so those must be deployed serially.

The Handel library orders service dependencies into levels that are deployed in parallel.
The first level deployed contains dependencies for the next level to be deployed, and so on.

# Service Deployer Contract
Each service is deployed by a package of code that knows how to update that service. In the simplest form, the service deployer is implemented by a single JS module file.

See the section below for information on the object types from the parameters in the contract.