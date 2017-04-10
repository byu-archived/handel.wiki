# Introduction
This page contains information about using DynamoDB service supported in Handel. This service provisions a DynamoDB table for use by other AWS services.

# Service Limitations
The following features are currently not supported:
* Local secondary indexes
* Global secondary indexes
* DynamoDB streams

# Parameters
| Parameter | Type | Required | Default | Description |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| partition_key | PartitionKey | Yes | | The ParitionKey element details how you want your partition key specified |
| sort_key | SortKey | No | None | The SortKey element details how you want your sort key specified. Unlike partition_key, sort_key is not required. |
| provisioned_throughput | ProvisionedThroughput | No | 5 for read and write | The ProvisionedThroughput element details how much provisioned IOPS you want on your table for reads and writes. |

### PartitionKey element
The PartitionKey element tells how to configure your partition key in DynamoDB. It has the following schema:
```yaml
partition_key:
  name: <key_name> 
  type: <String|Number>
```

### SortKey element
The SortKey element tells how to configure your sort key in DynamoDB. It has the following schema:
```yaml
sort_key:
  name: <key_name> 
  type: <String|Number>
```

### ProvisionedThroughput element
The ProvisionedThroughput element tells many IOPS to provision for your table for reads and writes. It has the following schema:
```yaml
sort_key:
provisioned_throughput:
  read_capacity_units: <Number>
  write_capacity_units: <Number>
```

# Example Handel File
```yaml
version: 1

name: my-ecs-app

environments:
  dev:
    webapp:
      type: dynamodb
      partition_key: # Required, NOT updateable
        name: MyPartionKey
        type: String
      sort_key:
        name: MySortKey
        type: Number
      provisioned_throughput:
        read_capcity_units: 6
        write_capacity_units: 6
```

# Service Updates
This DynamoDB service does not support updates since it will take the table out of commission when updated.

# Consuming this service
This service is not consumable by any other service, so you can't reference it in your dependencies for another service.