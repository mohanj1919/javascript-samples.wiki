
## Producer of revenue lift messages:

[contact_run](https://github.com/Bridg/bridg-esp/blob/master/lens/bin/contact_run) step of LENS process pushes revenue lift messages to SQS queue.

1. contact_run process outputs contacts files to `s3://bridg-lens/tmp/${client_code}/contacttxn/`
2. [lens_classify_revenue_lift](https://github.com/Bridg/bridg-esp/blob/master/lens/bin/lens_classify_revenue_lift) is executed for each file in `s3://bridg-lens/tmp/${client_code}/contacttxn/ ($contacttxn)` using parallel library. Processing steps in lens_classify_revenue_lift:
    * If no values are passed to start_date and end_date then, set start_date to 5 days before LENS run date, set end_date to one day before LENS run date.
    * If the transaction date (i.e, dt) of each record is in between start_date and end_date, then write the revenue lift contact, else skip and move to next record.
    * Example call : `parallel -q --retries 3 bash -o pipefail -c "fromfile {} | lens_classify_revenue_lift -c $client_code" ::: $(listdir $contacttxn/) | tofile $classified_revenue_lift`

3. The output files of `lens_classify_revenue_lift` step is picked and queued to SQS queue [revenueLiftEvents](https://sqs.us-west-2.amazonaws.com/992345807264/revenueLiftEvents). Sample SQS message :

    `{"amount":1.3,"account":"12345","accountId":"12345","bcid":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","txnDate":"2012-09-30T16:42:00Z"}`

## Consumer of Revenue Lift messages:

### Overview: 
An ECS service `insight_revenue_lift_consumer`, which runs the `revenue lift consumer`, consumes messages from `revenueLiftEvents` SQS queue and processes them.

This worker executes the [getMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L137) function  indefinitely to listen for messages in SQS queue.

When a message is queued, `getMessage()` method processes the contents of message by invoking [onMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L56) function

Each SQS message contains transaction and contact details.

Automation and Blast emails received by a contact are fetched from dynamoDB table [email_campaign_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=email_campaign_log) and processed and then saved to Keen.io and DynamoDB table [revenue_lift_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=revenue_lift_log).

### Detailed flow of actions when processing revenue lift messages

1. Ten messages are consumed at a time from [revenueLiftEvents](https://sqs.us-west-2.amazonaws.com/992345807264/revenueLiftEvents) SQS queue

2. If there is any error while getting messages then the process is killed, otherwise the messages are processed one by one by calling `onMessage() method`

3. If the message is successfully parsed into JSON then `save()` method in [customer-campaign-revenue.js](https://github.com/Bridg/bridg-insight/blob/develop/lib/customer-campaign-revenue.js) is called by passing the message as parameter.

4. Below are the actions performed inside the `save() method`:
    * Contact is fetched by using bcid present in message by using `/contact/bcid/:bcid` endpoint in bridg contacts API.
    * Account details are fetched by using the AccountID present in contact by using `/account/:accountId` in bridg accounts API.
    * Following validations are performed on a contact
        * Check against black list of emails. If the email of the contact is blacklisted then the contact is skipped from processing. For now there is only one email in the blacklisted emails, ['noemail@panerabread.com'].
        * Check if previously logged in DynamoDB table [revenue_lift_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=revenue_lift_log). If the email of the contact is previously logged in the DynamoDB table `revenue_lift_log`, then the contact is skipped from processing as the revenue is already attributed for this email.
    * Managing account of the contact is fetched by using accountID of the contact by calling `/account/parent` bridg API.
    * All emails received by this contact are fetched from dynamoDB table [email_campaign_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=email_campaign_log)
    * The emails are filtered to include only blast and automation campaigns.
    * The filtered emails are further filtered to include emails which are sent in the last seven days. Currently seven days is the default threshold of transaction.
    * All Automations and Blasts associated with emails are fetched and saved to Keen.io and Revenue Log by creating payloads for Automatios and Blasts.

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

    * Each payload is then sent to Keen.io by calling `addEvent()` method of Keen instance. `ProjectId` and `WriteKey` are required to send data to Keen.
    * Revenue object is logged into DynamoDB table, "revenue_lift_log".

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

    * After the `save()` method is executed the message is deleted from the queue.
    * After the initial ten messages are processed, the next ten messages are taken from the queue and processed by following steps 2-4.

## Message Revenue Calculation in [app.bridg.com](http://app.bridg.com/automation)

1. Message Revenue option in [automation](http://app.bridg.com/automation) screen calculates the revenue per contact. **Message Revenue** action fetches the revenue details from `getCampaignRevenueAnalyticsNew` endpoint of bridg analytics API.

Sample response from `getCampaignRevenueAnalyticsNew` : 

[{"revenue":62760.65000000001,"ruleId":465,"customerCount":3458},{"revenue":26035.260000000002,"ruleId":466,"customerCount":1321}]

2. The `getCampaignRevenueAnalyticsNew` end point calls on keen.io to fetch the revenue and customers details for the given period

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

3. In [automation](http://app.bridg.com/automation) screen, on receiving the response from bridg analytics API, revenue per customer is calculated as : 
    * revenue per customer = revenue/customerCount (values from analytics API)
