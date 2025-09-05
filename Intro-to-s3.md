**What is s3?**

AWS Services is like our home utilities that keep our projects run. It has following services: IAM, s3, sns, comprehend, rekognition, ec2, RDS, lambda

**Terminology**

AWS IAM: identity and access management 

AWS SNS: simple notification service 

AWS Comprehend: a natural language processing (NLP) service from Amazon Web Services that analyzes written text to extract insights like language, entities (people, places, brands), key phrases, and sentiment (positive, negative, or neutral) without requiring manual programming.

AWS Rekognition: a cloud-based service offered by Amazon Web Services (AWS) that provides image and video analysis capabilities using deep learning. It allows developers to easily add advanced computer vision features to their applications without requiring extensive machine learning expertise.

AWS EC2: Amazon Elastic Compute Cloud, is a web service that provides secure and resizable virtual servers (instances) in the cloud, allowing users to rent computing power on-demand. 

AWS RDS: a managed database service provided by Amazon Web Services (AWS) that simplifies the setup, operation, and scaling of relational databases in the cloud. 

AWS Lambda: a serverless compute service provided by Amazon Web Services (AWS) that allows users to run code without provisioning or managing servers.

**s3 Components - Buckets**

* Desktop folders
* Website storage
* Generate logs 

**Create boto3 client**
import boto3
s3=boto3.client('s3', region_name=REGION_NAME,
                     aws_access_key_id=AWS_KEY_ID,
                     aws_secret_access_key=AWS_SECRET)
bucket=s3.create_bucket(Bucket=Bucket_Name)
