# RAG-end-to-end-AWS-MLops

#Goal: 
What is RAG - 
what is mlops
what is aws
free tier

#Tool Stack:

#Steps: 


#Step 0: 
data - from where and why 
10-k 
get "txt" file for 10-k report for 2 companies - tesla and apple. 

from sec website - "link here" 
EDGAE system

these files will be stored in S3 -> raw_dosc -> 

# Step 1: 
create S3 bucket
what is s3 - 
create objects under here - embeddings, logs, mlflow, models, processed docs, raw docs

IAM
what is IAM 

# Step 2 - 
2.1 Lambda Ingestion
functions - ecomm ingest daily
          - ecomm chunker - is a container image

Image URI is pulled from ECR
S3 is trigger is attached. 


2.2 check on S3 trigger - 
event type - object created
prefix file - raw_docs/ 
raw docs to chunker

anytime ".txt" raw doc is uploaded -> lambda is triggered -> chunking 

2.3 s3 -> bucket -> object -> procssed_docs -> has chunked files in that folder


# step 3 - 

allow Ec2 to read from txt from proccessed docs + faiss + pull image from docker. 

