# Introduction
This page contains information on the contract for service deployers in Handel.

# Service Contract
A Handel service is a Javascript module that implements the following contract:
```javascript
/**
 * Checks the given service for required parameters and correctness. This provides
 * a fail-fast mechanism for configuration errors before deploy is attempted.
 *
 * @param {ServiceContext} serviceContext - The ServiceContext for the service to check
 * @returns {Array} - 0 or more String error messages
 */
exports.check = function(serviceContext) {
    return []; //TODO - NEEDS TO BE IMPLEMENTED
}

/**
 * Create resources needed for deployment that are also needed for dependency wiring
 * with other services
 *
 * @param {ServiceContext} serviceContext - The ServiceContext for the service to check
 * @returns {Promise.<PreDeployContext>} - A Promise of the PreDeployContext results from the pre-deploy
 */
exports.preDeploy = function(serviceContext) {
    //TODO - Do we need a security group on this thing?
    //I don't think you can even attach a security group to a non-VPC lambda, so that would mean
    //you can't connect services like EFS to this. This brings up the concept that some services
    //can only consume certain other services. I might need to introduce "consumable", "routable", and "consumed_services"
    //or something like that to each service so it explicitly says what it supports
}

/**
 * Bind two resources from PreDeploy together by performing some wiring action on them. An example * is to add an ingress rule from one security group onto another. Wiring actions may also be
 * performed in the Deploy phase if there isn't a two-way linkage. For example, security groups
 * probably need to be done in PreDeploy and Bind, but environment variables from one service to
 * another can just be done in Deploy
 *
 * Bind is run from the perspective of the service being consumed, not the other way around.
 *
 * Do not use this phase for creating resources. Those should be done either in PreDeploy or Deploy.
 * This phase is for wiring up existing resources from PreDeploy
 *
 * @param {ServiceContext} ownServiceContext - The ServiceContext of the service being consumed
 * @param {PreDeployContext} ownPreDeployContext - The PreDeployContext of the service being consumed
 * @param {ServiceContext} dependentOfServiceContext - The ServiceContext of the service consuming this one
 * @param {PreDeployContext} dependentOfPreDeployContext - The PreDeployContext of the service consuming this one
 * @returns {Promise.<BindContext>} - A Promise of the BindContext results from the Bind
 */
exports.bind = function(ownServiceContext, ownPreDeployContext, dependentOfServiceContext, dependentOfPreDeployContext) {}

/**
 * Deploy the given resource, wiring it up with results from the DeployContexts of services
 * that this one depends on. All dependencies are guaranteed to be deployed before the ones
 * consuming them
 *
 * @param {ServiceContext} ownServiceContext - The ServiceContext of the service being deployed
 * @param {PreDeployContext} ownPreDeployContext - The PreDeployContext of the service being deployed
 * @param {Array<DeployContext>} dependenciesDeployContexts - The DeployContexts of the services that this one depends on
 * @returns {Promise.<DeployContext>} - A Promise of the DeployContext from this deploy
 */
exports.deploy = function(ownServiceContext, ownPreDeployContext, dependenciesDeployContexts) {}
```
See the next section (Service Contract Objects) for information on the parameters and return value types for the methods in this contract.

# Service Contract Objects
Each method in the Handel service contract takes and returns specific object types. These types are defined in simple classes in the [datatypes](https://github.com/byu-oit-appdev/handel/tree/master/lib/datatypes) directory of the Handel library. 

In that datatypes directory, each object type is defined in its own file. For example, the BindContext object is defined in the file at [lib/datatypes/bind-context.js](https://github.com/byu-oit-appdev/handel/blob/master/lib/datatypes/bind-context.js)