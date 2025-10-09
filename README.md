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

raw_docs - apple_10k.txt
          - tesla_10k.txt

processed docs -apple_10k and tesla_10k (all the chuncked data) 
          - reranker_data -> train.jsol and val.jsonl

models
logs
mlflow

s3://ecomm-forecast-690695877389-us-east-1/embeddings/finance-rag-embedder-train/output/model.tar.gz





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

- ssh into ec2 -> install docker and aws cli -> build image -> minilm generate embedding faiss - cpu to build faiss index - a script that downloads chunked texts -> computes embeddings -> builds faiss index, uploads to mebeddings.
- open shell through ec2
- install boto3,faiss, minlim

- embedder.py - generate vector embeddings and use faiss to index them & back to embeddings in s3 (index.faiss and docstore.json)
- this uses boto3, faiss & fastembed -> text embeddings

- create dockerf file
- to define reproducible & runtime
- use python 3.9-slim & libgomp1 - to avoid faisaa runtime errors.

- build docker image verify it

- push iamge to ecr
- more docker image of ec2 to ecr
- log docker to ecr
- tag image with ecr uri
- push to ecr
- verify ecr -> check repo-> should have images

- create embeddings using sagemaker
- code loads txt, calls pretrained embedding, generates embeddings

- SM runs/ trains - docker image
- from ecr
- ???? ec2 - SM - embedder...

- SM - train job = instance = ml.m4.xlarge
- SM copies data from processed docs to data/ train
- image - v fast runs embedder.py to ml/model..
- SM uploads from ml/ model to embeddings as model.tar.gz

 # step 4 
 
  




  













