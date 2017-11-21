# Introduction
This document contains information about how lifecycles execute when Handel runs.

Each *Lifecycle* consists of a series of *Phases* that execute in order. Some of the phases require multiple executions for each *dependency level* when there are multiple services that depend on each other.

# The Dependency Graph
In order to deploy correctly, Handel must first deploy the services that are depended on by other services. For example, if a Beanstalk service uses an EFS mount, the EFS mount must be deployed first in order for Beanstalk to deploy successfully.

This means Handel must calculate a dependency graph during the lifecycles, which help it know which services need to be deployed first. It calculates a *leveled* dependency graph, where each service in a level *n* depends on one or more services in the level *n-1*. Services in *level 0* are ones that don't depend on any services.

Once this graph is calculated, it is used to execute the *Bind* and *Deploy* phases for services on each level.

# Parallel Execution
Many of the phase types execute their service deployer actions in parallel. For example, the *Check* phase executes check on all the service definitions in parallel. Wherever Handel can safely do so, it executes actions in parallel. Some phase types, such as the *ConsumeEvents* phase, need to be executed sequentially due to potential race conditions when modifying the same resource.

# Deploy Lifecycle
The Deploy Lifecycle consists of the following phases:

1. Check
2. PreDeploy
3. For each dependency level:
   1. Bind
   2. Deploy
5. ConsumeEvents
6. ProduceEvents

The following sequence diagram illustrates the above steps graphically:

[[/images/handel-deploy-lifecycle-sequence.jpg]]

## Lifecycle Example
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
