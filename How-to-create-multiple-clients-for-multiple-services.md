Case scenario and code:

Eva knows that she will often have to work with more than one service at once. She wants to practice creating two separate clients for two different services in boto3. When she is building her workflows, she will make multiple Amazon Web Services interact with each other, with a script executed on her computer. Her AWS key id and AWS secret have been stored in AWS_KEY_ID and AWS_SECRET respectively.

Code to help Eva initialize a boto3 client for S3, and another client for SNS. s3 client will be used to list the buckets in s3 and sns client will be used to list topics that Eva can publish to. 
