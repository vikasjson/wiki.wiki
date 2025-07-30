## Setup SNS with DLQ

Step1: Create a sns topic to your aws account

Step2: Create a SQS as DLQ

Step3: Set Queue Access Policy for your topic ARN

`{
  "Version": "2012-10-17",
  "Id": "sns-dlq-policy",
  "Statement": [
    {
      "Sid": "AllowSNSToSendToDLQ",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:169543XXXXXX:OwnerServiceBookingSubDLQ",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:169543XXXXXX:owner-service-booking-event"
        }
      }
    }
  ]
}`

Step4: Create a subscription to your topic and add the protocol like: Https Endpoint/Lambda Function/SQS etc and add the DLQ in the Redrive policy section