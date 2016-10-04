## Overview

### Revenue Lift SQS messages:
When LENS is run for a client, during `contact_run` step the classified revenue contacts are queued to `revenueLiftEvents` SQS queue for processing

### Revenue Lift Consumer:
An ECS service `insight_revenue_lift_consumer`, which runs the `revenue lift consumer`, consumes messages from `revenueLiftEvents` SQS queue and processes them.
This worker executes the `[getMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L137) function`  indefinitely to listen for messages in SQS queue.
When a message is queued, `getMessage()` method processes the contents of message by invoking `[onMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L56) function`
Each SQS message contain details of a transaction and contact details.

Automation and Blast emails received by a contact are fetched from dynamoDB table called "email_campaign_log" and are processed and saved to Keen.io and DynamoDB table called "revenue_lift_log". 