## Overview

### Source of SQS messages:
The classified revenue lift contacts are queued to **revenueLiftEvents** SQS queue for processing, during `contact_run` setp of `LENS run process`.

### Revenue lift consumer:
An ECS service `insight_revenue_lift_consumer`, which runs the `revenue lift consumer`, consumes messages from `revenueLiftEvents` SQS queue and processes them.

When a message is queued, `getMessage()` method present in `revenue_lift_consumer.js` is called.

Each message contain details of a transaction and contact details.

Automation and Blast emails received by a contact are fetched from dynamoDB table called "email_campaign_log" and are processed and saved to Keen.io and DynamoDB table called "revenue_lift_log". 