What is s3?

<img width="439" height="386" alt="image" src="https://github.com/user-attachments/assets/9aff2df5-ddda-4c67-8d7c-f33454571575" />





Terminology

AWS IAM: identity and access management 
AWS SNS: simple notification service 
AWS Comprehend: a natural language processing (NLP) service from Amazon Web Services that analyzes written text to extract insights like language, entities (people, places, brands), key phrases, and sentiment (positive, negative, or neutral) without requiring manual programming.
AWS Rekognition: a cloud-based service offered by Amazon Web Services (AWS) that provides image and video analysis capabilities using deep learning. It allows developers to easily add advanced computer vision features to their applications without requiring extensive machine learning expertise.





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
