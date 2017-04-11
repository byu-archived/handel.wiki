# Introduction
This document contains information about the SQS service supported in Handel. This Handel service provisions an SQS queue for use by your applications.

# Service Limitations
TODO

# Parameters
| Parameter | Type | Required | Default | Description |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| queue_type | string | No | regular | The type of queue to create. Allowed values are "regular" and "fifo". |
| delay_seconds | string | No | 0 | The amount of time the queue delays delivery of messages. |
| content_based_deduplication | boolean | No | false | Whether to enable content-based deduplication. This value only applies when the queue_type is "fifo". |
| max_message_size | number | No | 262144 | The max message size in bytes. Allowed values: 0 - 262144 |
| message_retention_period | number | No | 345600 | The amount of time in seconds to retain messages. Allowed values: 60 - 1209600 |
| visibility_timeout | number | No | 30 | The amount of time a message will be unavailable after it is delivered from the queue. Allowed values: 0 - 43200 |

# Example Handel File
This Handel file shows an SQS service being configured:
```yaml
TODO
```

# Consuming this service
TODO