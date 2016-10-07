
![revenue lift overview](https://s3.amazonaws.com/assets.dev.bridg.com/uploads/github-wiki/bridg-insight/revenue_lift_overview.png)

## Producer:

### lens_run

lens_run step fetches data from txn table (for the client from hive), partitions the customers transactions and puts data into S3 (`s3://bridg-lens/tmp/${client_code}/custtxn`) :
    * Reads data from txn table
    * `lens_customer_partitioner` step of lens_run 
    * lens_run step of LENS process reads data from txn table and puts files into S3 `s3://bridg-lens/tmp/${client_code}/custtxn`

### contact_run

contact_run is executed after lens_run. 

It processes the files present in S3 (`s3://bridg-lens/tmp/${client_code}/custtxn ($custtxn)`) to identify the contacts and classifies into segements. 

It also classifies the revenue lift contacts and pushes these into SQS queues.

1. txn_contactizer: 

It initializes the bcid for each record present in each file of S3 (`s3://bridg-lens/tmp/${client_code}/custtxn`). Then puts the modified files in S3 (`s3://bridg-lens/tmp/${client_code}/contacttxn/`)

2. lens_classify_revenue_lift:

It checks whether the transaction records are ordered by bcid and transaction date. If not ordered then throws "sequence is not ordered"
error and moves to next file. If ordered then processes the file contents.

All records which have transaction date within 5 days from the LENS run date are put into `s3://bridg-contact/${client_code}/reports/${run_id}/classified_revenue_lift` file

Each record is in `classified_revenue_lift` file in the following format:
    {
      'accountId': account_id,
      'bcid': bcid,
      'txnDate': t.dt,
      'amount': t.amount
    }

3. push to SQS

Read data from `s3://bridg-contact/${client_code}/reports/${run_id}/classified_revenue_lift` file and push the revenue lift contacts into SQS queue [revenueLiftEvents](https://sqs.us-west-2.amazonaws.com/992345807264/revenueLiftEvents)

sample SQS message :

    `{"amount":1.3,"account":"12345","accountId":"12345","bcid":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX","txnDate":"2012-09-30T16:42:00Z"}`

## Consumer: 

