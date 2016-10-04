## Overview

### Revenue Lift SQS messages:
During **contact_run** step of **LENS process**, the classified revenue contacts are queued to **revenueLiftEvents** SQS queue for processing.

sample SQS message :

`{"amount":1.3,"account":"12345","accountId":"12345","bcid":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","txnDate":"2012-09-30T16:42:00Z"}`

### Revenue Lift Consumer:
An ECS service `insight_revenue_lift_consumer`, which runs the `revenue lift consumer`, consumes messages from `revenueLiftEvents` SQS queue and processes them.

This worker executes the [getMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L137) function  indefinitely to listen for messages in SQS queue.

When a message is queued, `getMessage()` method processes the contents of message by invoking [onMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L56) function
Each SQS message contain details of a transaction and contact details.

Automation and Blast emails received by a contact are fetched from dynamoDB table called "email_campaign_log" and are processed and saved to Keen.io and DynamoDB table called "revenue_lift_log".

## Detailed flow of actions when processing revenue lift messages

1. Ten messages are consumed at a time from [revenueLiftEvents](https://sqs.us-west-2.amazonaws.com/992345807264/revenueLiftEvents) SQS queue. 

2. If there is any error while getting messages then the process is killed, otherwise the messages are processed one by one by calling onMessage() method.



