# Introduction
This page contains information about the structure of the Handel file

# Handel File Specification
The Handel file is a YAML file that must conform to the following specification:
```yaml
version: 1

name: <name of the app being deployed>

environments:
  <environment name>:
    <service name>:
      type: <service type>
      <service_param>: <param_value>
      dependencies:
      - <service name>
```