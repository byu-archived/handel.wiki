# Introduction
This document contains information about using Handel from the command-line.

# CLI Usage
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