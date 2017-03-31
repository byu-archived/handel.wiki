# Introduction
This page contains information about using DynamoDB service in Handel

# Service Parameters
```yaml
partition_key: # Required, NOT updateable
  name: <partition_key>
  type: Number|String

sort_key: # Optional, NOT updateable
  name: <sort_key> 
  type: Number|String

provisioned_throughput:
  read_capcity_units: <number>
  write_capacity_units: <number>
```