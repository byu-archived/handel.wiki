# Introduction
This document contains information about how lifecycles execute when Handel runs.

Each *Lifecycle* consists of a series of *Phases* that execute in order. These Phases are woven together a bit during deploy of an application that contains more than one service.

# The Dependency Graph
In order to deploy correctly, Handel must first deploy the services that are depended on by other services. For example, if a Beanstalk service uses an EFS mount, the EFS mount must be deployed first in order for Beanstalk to deploy successfully.

This means Handel must calculate a dependency graph during the lifecycles, which help it know which services need to be deployed first. It calculates a *leveled* dependency graph, where each service in a level *n* depends on one or more services in the level *n-1*. Services in *level 0* are ones that don't depend on any services.

# Deploy Lifecycle
The Deploy Lifecycle consists of the following phases:

1. Check
2. PreDeploy
3. For each level:
   1. Bind
   2. Deploy
5. ConsumeEvents
6. ProduceEvents

Consider the follwoing Handel application:

```yaml
version: 1

name: my-app

environments:
  dev:
    A:
      type: beanstalk
      path_to_code: .
      solution_stack: 64bit Amazon Linux 2017.03 v4.1.0 running Node.js
      dependencies:
      - B
    B:
      type: efs
```

This Handel application creates a Beanstalk webapp (Service *A*) with an EFS mount (Service *B*) as a dependency.

Remember that Handel puts services into levels based on their dependency graph. In the above example, service B would be in level 0, and service A would be in level 1. This means that the Bind and Deploy phases of B's deployment need to be executed before A's Bind and Deploy phases can be executed.

To deploy this application, the deploy lifecycle executes the following phases:

1. Check A and B in parallel
2. PreDeploy A and B in parallel
3. Bind Level 0 - Bind A->B
4. Deploy Level 0 - Deploy B
5. Bind Level 1 - No action, A is not bound to anything that depends on it.
6. Deploy Level 1 - Deploy A
7. Consume Events - No action since A doesn't consume events
8. Produce Events - No action since B doesn't produce events.
