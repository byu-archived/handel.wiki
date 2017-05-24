# Introduction
This document contains information on the architecture of the Handel library.

# Handel Architecture
The following diagram describes the architecture of Handel:

[[/images/handel-architecture.jpg]]


## Lifecycles
Essentially, the Handel CLI supports multiple *lifecycles*. There are currently three lifecycles:

* Deploy - Deploys an application from a Handel file.
* Delete - Deletes an environment in a Handel file.
* Check - Checks the Handel file for errors

Each of these lifecycles runs through a series of *phases*. The following section explains the phases used by each lifecycle.

### Deploy Lifecycle
The Deploy lifecycle uses the following phases:

1. Check
2. PreDeploy
3. Bind
4. Deploy
5. ConsumeEvents
6. ProduceEvents

### Delete Lifecycle
The Delete lifecycle uses the following phases:

1. UnDeploy
2. UnBind
3. UnPreDeploy

### Check Lifecycle
The Check lifecycle uses the following phase:

1. Check

## Service Deployers
The Phases in a Lifecycle interact with methods in *Service Deployers*. Each Handel service is implemented by a single Service Deployer.

Each service deployer implements a contract that is called by the Phases in a Lifecycle. See [[Creating-a-New-Service-Deployer]] for information on the Service Deployer contract.

For example, when the *Deploy* phase executes for an EFS service, the phase calls the *deploy* method in the EFS Service Deployer

## Supporting Modules
In addition to Lifecycles, Phases, and Service Deployers, there are some supporting modules used by multiple layers of the library. For example, there is an account config module that the library can use to obtain information from the account config file provided to Handel.