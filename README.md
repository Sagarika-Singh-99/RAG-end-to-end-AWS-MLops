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

Lambda - 
chunking - chunking, dividing files into smaller bits
embeddings/ vector database cannot handle direct huge txt files, hence we chunk it. 
raw docs -> lambda chunker -> proccessed files 

create ECR - elastic container registry (chunker here) 
ecr stores container
container - image for lambda to pull, packaged file system + entry point (code + runtime) 
this will build it locallty in docker stores in ECR, run in lambda

install docker 

create lambda code and dockerfiles
lambda reads files - splits into chunks and sends docs to s3

push image to ecr
complie code into a container
image and push it to ecr so lambda can run it. 

s3 -> dataflow -> lambda files here 

push image to ecr

docker file -> docker build -> docker image -> uses docker tag and names image -> docker push -> uploads images to ecr -> lambda takes image from here and code and files from s3 -> proccsessed files. 

docker image = python runtime
app.py - ingestion/ chunking logic
entry point
handler - has python env on which lambda will run 

# step 3 - 
allow ec2 to read from txt from processed docs + faiss + pull image from docker 

3.1 - IAM role - EF-ec2 train role
attached 3 policies here - rags3inline, ec2inline, cloudwatch 

this role - reads chunked files, save embeddings (FAISS), find files, cloudwatch, runs container files via docker to read chuncked files, generate embeddings. 


- create ec2 security group
- sc2 -> security group -> SSH and my IP
- tag your SG here

- lanuch ec2
- AMI (amazon machine image)
- amazon linux 2023 k...
- t3.micro
- download key pair + .pem

- build docker image for embedder
- set up ECR
- private repo -> lambda chunker image, ec2 embedder + faisaa, with AES - 256 - free and simple (both mutable, scan to push enabled and aes-256)

- ssh into ec2 -> install docker and aws cli -> build image 




  



















# step 3 - 

allow Ec2 to read from txt from proccessed docs + faiss + pull image from docker. 

3.1 - 

