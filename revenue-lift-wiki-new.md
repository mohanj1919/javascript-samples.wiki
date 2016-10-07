
![revenue lift overview](https://s3.amazonaws.com/assets.dev.bridg.com/uploads/github-wiki/bridg-insight/revenue_lift_overview.png)

## Producer:

### lens_run

lens_run step fetches data from txn table (for the client from hive), partitions the customers transactions and puts data into S3 (`s3://bridg-lens/tmp/${client_code}/custtxn`)

### contact_run

contact_run is executed after lens_run. 

It processes the files present in S3 (`s3://bridg-lens/tmp/${client_code}/custtxn ($custtxn)`) to identify the contacts and classifies into segements. 

It also classifies the revenue lift contacts and pushes these into SQS queues.

1. txn_contactizer: 
    * It initializes the bcid for each record present in each file of S3 (`s3://bridg-lens/tmp/${client_code}/custtxn`).
    * Then puts the modified files in S3 (`s3://bridg-lens/tmp/${client_code}/contacttxn/`)

2. lens_classify_revenue_lift: 
    * It checks for the transaction records are ordered by bcid and transaction date. If not ordered then throws "sequence is not ordered" error and moves to next file. If ordered then processes the file contents.
    * All records which have transaction date within 5 days from the LENS run date are put into `s3://bridg-contact/${client_code}/reports/${run_id}/classified_revenue_lift` file
    * Records in `classified_revenue_lift` is in the following format:
          
          {
            'accountId': <account_id>,
            'bcid': <bcid>,
            'txnDate': <transaction_date>,
            'amount': <transaction_amount>
          }

3. push to SQS:
  * Read data from `s3://bridg-contact/${client_code}/reports/${run_id}/classified_revenue_lift` file and push the revenue lift contacts into SQS queue [revenueLiftEvents](https://sqs.us-west-2.amazonaws.com/992345807264/revenueLiftEvents)
  * SQS message : `{"amount":1.3,"account":"12345","accountId":"12345","bcid":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","txnDate":"2012-09-30T16:42:00Z"}`

## Consumer

An ECS service `insight_revenue_lift_consumer` runs the `revenue_lift_consumer` worker which consumes messages from `revenueLiftEvents` SQS queue to process.

Each SQS message contains transaction and contact details.

When a message is queued, [getMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L137) method processes the contents of message by invoking [onMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L56) function.

Automation and Blast emails received by a contact are fetched from dynamoDB table [email_campaign_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=email_campaign_log).

These contacts are processed and saved to Keen.io and DynamoDB table [revenue_lift_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=revenue_lift_log).

### validate message

* Fetches the contact in SQS message by using `/contact/bcid/:bcid` endpoint in bridg contacts API.

* Validate the contact with following conditions: 
    * Check against black list of emails. If the email of the contact is blacklisted then the contact is skipped from processing. For now there is only one email in the blacklisted emails, ['noemail@panerabread.com'].
    * Check if the contact is previously logged in DynamoDB table [revenue_lift_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=revenue_lift_log). If it is logged then the contact is skipped from processing as the revenue is already attributed for this email.

### preapare payload for keen and dynamo

* All emails received by a contact are fetched from dynamoDB table [email_campaign_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=email_campaign_log)
    * Blast and automation campaign emails are filtered from the received emails.
    * These emails are further filtered to get emails which are sent in the last seven days. (Currently seven days is the default threshold of transaction).
    * These filtered emails are saved to Keen.io and Revenue Log by creating payloads for Automations and Blasts.

      Example payload :

          var payload = {
            bcid: bcid,
            contactId: result.contact.id,
            contactEmail: result.contact.email,
            txnDate: txnDateStr,
            when: campaign.when,
            amount:amount,
            timezone: result.account.timezone_id,
            accountId:result.contact.account_id,
            corporateAccountId: result.managing_account.id,
            emailTemplate: campaign.log.emailTemplate
          };
          if(campaign.type === 'automation') {
            _.extend(payload, {
              ruleId: campaign.id,
              ruleName: campaign.name,
              ruleAction: campaign.action,
              executorId: campaign.log.executorId
            });
          } else {
            _.extend(payload, {
              blastId: campaign._id,
              blastName: campaign.name
            });
          }

### save to dynamo and keen

* Each payload is sent to Keen.io by calling `addEvent()` method of Keen instance.
* Revenue object is logged into DynamoDB table, `revenue_lift_log`

  Sample dynamo object :

      var item = {
          'email':          {'S': obj.contactEmail + ''},
          'txnDate':        {'S': obj.txnDate + ''},
          'bcid':           {'S': obj.bcid + ''},
          'emailTemplate':  {'S': obj.emailTemplate + ''},
          'contactId':      {'N': obj.contactId + ''},
          'accountId':      {'N': obj.accountId + ''},
          'corporateAccountId': {'N': obj.corporateAccountId + ''},
          'amount':         {'N': obj.amount + ''}
        };

        if(obj.blastId) {
          _.extend(item, {
            'blastId': {'S': obj.blastId + ''}
          });
        }

        if(obj.ruleId && obj.executorId) {
          _.extend(item, {
            'ruleId': {'N': obj.ruleId + ''},
            'executorId': {'N': obj.executorId + ''}
          });
        }

## Message Revenue Calculation in [app.bridg.com](http://app.bridg.com/automation)

Message Revenue option in [automation](http://app.bridg.com/automation) screen calculates the revenue per contact. **Message Revenue** action fetches the revenue details from `getCampaignRevenueAnalyticsNew` endpoint of bridg analytics API.

`Response from **getCampaignRevenueAnalyticsNew **endpoint : 

[{"revenue":62760.65000000001,"ruleId":465,"customerCount":3458},{"revenue":26035.260000000002,"ruleId":466,"customerCount":1321}]`

* The `getCampaignRevenueAnalyticsNew` end point calls on keen.io to fetch the revenue and customers details for the given period.

  Following is the query/filters used to fetch data from keen.io : 

      var filter = [{
        'property_name': 'corporateAccountId',
        'operator': 'eq',
        'property_value' : req.account_id
      },
      {
        'property_name': refIdName,
        'operator': 'in',
        'property_value' : refIds
      }];

      var revenueSumQuery = new Keen.Query('sum', {
        eventCollection: config.analytics.revenueLift,
        groupBy: [refIdName],
        targetProperty: 'amount',
        max_age: 60*60*2,
        timeframe: timeframe || 'this_month',
        filters: filter
      });

      var customerCountQuery = new Keen.Query('count', {
        eventCollection: config.analytics.revenueLift,
        groupBy: [refIdName],
        max_age: 60*60*2,
        timeframe: timeframe || 'this_month',
        filters: filter
      });

* In [automation](http://app.bridg.com/automation) screen, on receiving the response from bridg analytics API, revenue per customer is calculated as : 
    * revenue per customer = revenue/customerCount (values from analytics API)

