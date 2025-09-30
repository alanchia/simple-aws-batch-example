# Run a job in AWS Batch 

This repo assumes that you have already set up an AWS Batch compute environment in EC2. 

## ECR related 
### Create an ECR repo to hold this container image 
```bash 
aws ecr create-repository \
  --repository-name hello-world-batch \
  --region ap-southeast-1 \
  --profile free
```


### Create a Dockerfile

```bash
FROM alpine:3.20

# Create a text file with hello world
RUN echo "hello world" > /abc.txt

# Default command just prints it
CMD ["cat", "/abc.txt"]
```

### Build a Docker image
```bash
# Authenticate Docker with ECR
aws ecr get-login-password \
  --region ap-southeast-1 \
  --profile free \
  | docker login \
    --username AWS \
    --password-stdin 88888888.dkr.ecr.ap-southeast-1.amazonaws.com

# Build the image
docker build -t hello-world-batch .
```
### Push image to ECR 
```bash 
# Tag the image with the full ECR repo path
# This tells Docker - Take my local image hello-world-batch:latest
# Create another tag for it that points to my ECR repo: 88888888.dkr.ecr.ap-southeast-1.amazonaws.com/hello-world-batch:latest
docker tag hello-world-batch:latest \
88888888.dkr.ecr.ap-southeast-1.amazonaws.com/hello-world-batch:latest

# Push it up
docker push 88888888.dkr.ecr.ap-southeast-1.amazonaws.com/hello-world-batch:latest
```
### Create Batch Job definition 
Create `job-def.json`
```bash 
cat > job-def.json <<EOF
{
  "jobDefinitionName": "hello-world-jobdef",
  "type": "container",
  "containerProperties": {
    "image": "88888888.dkr.ecr.ap-southeast-1.amazonaws.com/hello-world-batch:latest",
    "vcpus": 1,
    "memory": 512,
    "command": ["cat", "/abc.txt"],
    "jobRoleArn": "arn:aws:iam::88888888:role/ecsTaskExecutionRole"
  }
}
EOF
 
```

### Register job definition 
```bash 
aws batch register-job-definition \
  --cli-input-json file://job-def.json \
  --region ap-southeast-1 \
  --profile free
```

### Create job execution role 
Create `batch-execution-policy.json` 

```json 
cat > batch-execution-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
EOF
```

Create a role - ecsTaskExecutionRole
```bash 
aws iam create-role \
  --role-name ecsTaskExecutionRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": { "Service": "ecs-tasks.amazonaws.com" },
        "Action": "sts:AssumeRole"
      }
    ]
  }' \
  --profile free
```

Check if role was created 
```bash
aws iam get-role --role-name ecsTaskExecutionRole --profile free
```

Create a policy BatchExecutionPolicy and attach it to ecsTaskExecutionRole
```bash
aws iam put-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-name BatchExecutionPolicy \
  --policy-document file://batch-execution-policy.json \
  --profile free
```


Optional if you want read/write from S3 
```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject",
    "s3:ListBucket"
  ],
  "Resource": [
    "arn:aws:s3:::alan-s3-bucket-step-function",
    "arn:aws:s3:::alan-s3-bucket-step-function/*"
  ]
}
```
### Register job definition 
```bash 
aws batch register-job-definition \
  --cli-input-json file://job-def.json \
  --region ap-southeast-1 \
  --profile free
```

### Submit a job 
```bash
aws batch submit-job \
  --job-name hello-world-test \
  --job-queue arn:aws:batch:ap-southeast-1:88888888:job-queue/MyJobQueue \
  --job-definition hello-world-jobdef \
  --region ap-southeast-1 \
  --profile free
```
