# SQS and SNS Integration

## Aim
To integrate Amazon SNS with Amazon SQS for message delivery.

## Description
Amazon SNS and SQS integration allows messages published to an SNS topic to be automatically delivered to subscribed SQS queues.

## Procedure
1. Create an SNS topic.
2. Create an SQS standard queue.
3. Open the SNS topic.
4. Create an SQS subscription using the queue ARN.
5. Configure the required queue permissions.
6. Publish a test message to the SNS topic.
7. Open the SQS queue and poll for messages.
8. Verify that the published message is received.

## Result
Successfully integrated Amazon SNS with Amazon SQS and verified message delivery.
