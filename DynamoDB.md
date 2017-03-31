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

Updateable parameters:
None: Updates will take the database out of commission while updating. You must manually change the parameters in DynamoDB at an opportune time for your service.