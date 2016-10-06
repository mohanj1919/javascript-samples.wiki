## Overview

### Source of revenue Lift SQS messages:
During **contact_run** step of **LENS process**, the classified revenue contacts are queued to **revenueLiftEvents** SQS queue for processing.

### Contact_run step in LENS process

[contact_run](https://github.com/Bridg/bridg-esp/blob/master/lens/bin/contact_run) processing steps:

Hereinafter `s3://bridg-lens/tmp/${client_code}/custtxn/` is referred as `$custtxn`,

`s3://bridg-lens/tmp/${client_code}/contacttxn/` is referred as `$contacttxn`,

`s3://bridg-contact/${client_code}/reports/${run_id}/updated_contacts` is referred as `$updated_contacts`

1. gets `lens/contact_run/suppress` client configuration from Dynamo db. If the `lens/contact_run/suppress` value is set!
do nothing and return. else proceed.

2. gets the `bcid_by_cif.db.gz` file of the client, for which LENS is running, from S3 `s3://bridg-contact/${client_code}/bcid_by_cif.db.gz` saves into `$bcid_by_cif_local` variable

3. gets the `cifmap.gz` from `s3://bridg-lens/tmp/${client_code}/` and saved to `$cifmap` variable

4. if `lens/cifmap/suppress` client configuration (in Dynamo db) is set, then set the `$cifmap_arg` to `--cifmapfile $cifmap` else set it to `""`

5. runs [lens_contact_identifier](https://github.com/Bridg/bridg-esp/blob/master/lens/bin/lens_contact_identifier) for each file in `$custtxn` and writes the output to `$updated_contacts`

`lens_contact_identifier` identifies contacts and puts them in `$updated_contacts` file.

example call: `fromfile $custtxn/ | LC_ALL=C sort | lens_contact_identifier -c $client_code -b $bcid_by_cif_local $cifmap_arg | tofile $updated_contacts`

"LC_ALL=C sort" command forces applications to use the default language for output, and forces sorting to be bytewise.

6. runs [txn_contactizer](https://github.com/Bridg/bridg-esp/blob/master/lens/bin/txn_contactizer) for each file in `$custtxn` using parallel library, and writes the output to `$contacttxn/{/}`

`txn_contactizer` gets the bcid value from `bcid_by_cif` db file ($bcid_by_cif_local) and sets this value for bcid in the contact record.

example call : `parallel --retries 3 "fromfile {} | txn_contactizer -b $bcid_by_cif_local | LC_ALL=C sort | tofile $contacttxn/{/}" ::: $(listdir $custtxn/)`

7. runs [lens_classify_revenue_lift](https://github.com/Bridg/bridg-esp/blob/master/lens/bin/lens_classify_revenue_lift) for each file in `$contacttxn` using parallel library

example call : parallel -q --retries 3 bash -o pipefail -c "fromfile {} | lens_classify_revenue_lift -c $client_code" ::: $(listdir $contacttxn/) | tofile $classified_revenue_lift

    * Fetch config for the client
    * File is processed as follows
        * gets the data from the file
        * checks wether the data is ordered by **cus** and **date** 

        `sample cus: 001cff5b-ef39-4f8d-897d-756970601aa3 (first column), dt: 2015-07-29T15:38:00 (second column))`
        * set start_date to 5 days before LENS run date. set end_date to one day before LENS run date.
        * if the transaction date (i.e, dt) of each record is in between start_date and end_date (start_date and end_date are set in 2.3 step), then write the revenue lift contact, else skip and move to next record.

8. Queue the revene lift messages to SQS queue

sample SQS message :

`{"amount":1.3,"account":"12345","accountId":"12345","bcid":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","txnDate":"2012-09-30T16:42:00Z"}`

### Revenue Lift Consumer:
An ECS service `insight_revenue_lift_consumer`, which runs the `revenue lift consumer`, consumes messages from `revenueLiftEvents` SQS queue and processes them.

This worker executes the [getMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L137) function  indefinitely to listen for messages in SQS queue.

When a message is queued, `getMessage()` method processes the contents of message by invoking [onMessage()](https://github.com/Bridg/bridg-insight/blob/develop/revenue-lift-consumer.js#L56) function

Each SQS message contains details of a transaction and contact details.

Automation and Blast emails received by a contact are fetched from dynamoDB table [email_campaign_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=email_campaign_log) and processed and then saved to Keen.io and DynamoDB table [revenue_lift_log](https://us-west-2.console.aws.amazon.com/dynamodb/home?region=us-west-2#tables:selected=revenue_lift_log).

## Detailed flow of actions when processing revenue lift messages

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
