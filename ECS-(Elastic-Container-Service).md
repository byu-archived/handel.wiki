# Introduction
This page contains information about using DynamoDB service in Handel

# Service Parameters
TODO - Convert this to table.
ECS is not fully supported yet. Many parameters are not supported yet.
```yaml
image_name: <the name of the Docker image to pull>
max_mb: <max memory to use in MB>
cpu_units: <min cpu units>
port_mappings:
- <port>
environment_variables:
  <key>: <value>
```