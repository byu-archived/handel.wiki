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

# Limits
The following limits exist on names in the deploy spec:
TODO - Convert to Table
```
app name: 15 characters
environment name: 10 characters
service name: 10 characters
```
There may be other service-specific limits. See the [[Supported Services]] section for information on service-specific limits.