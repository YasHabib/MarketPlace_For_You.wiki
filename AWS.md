# Initial Setup
* Create a root account
* Create IAM (identity access management)
* Use IAM to log in.
* Ensure the region is always set right. (ie. Canada)
* EBS needs to access S3 and container registry (ECR) so it can take docker images, to do that
* * Change Roles: Click aws-elasticbeanstalk-ec2-role -> Attach Policy -> AmazonS3FullAccess, AmazonEC2ContainerRegistryFullAccess and AmazonEC2ContainerRegistryPowerUser

## Access
* Permission: Permissions can be added to users (ie accessing AWS services from outside such as the user's device)
* Roles: Which AWS service can communicate with other services. 

# RDS (Relational database service)
* Create Database -> Standard Create -> Engine type (Database)

* DB storage: keep it default unless using it for backup, then select Magnetic
* Public Access: Set to Yes as it can be connected to the local machine. 
* Create New VPC and name it.

Additional Configuration
* Initial Database name

* Once the DB is complete, note down the Endpoint as it'll be used to make the connection string. 
* 

# Elastic Container Registry (for docker container registry)
* Create a repository by clicking Get Started
* name the repository and create it, Record the URL (not necessary)

# S3 Bucket
* Create Bucket (for local/dev environment)
* Name the bucket (note that S3 are not tied to region but unique across all AWS account)
* Keep ACL disabled unless there are multiple owners to the bucket or a different account. 
* Unblock all public access and create the bucket.
* Create a bucket and go into the Permission tab to create a policy.
```
{
    "Version":"2012-10-17",
    "Statement": [
        {
            "Sid":"PublicRead",
            "Effect":"Allow",
            "Principal":"*",
            "Action":[
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource":"*bucket ARN*/*"
        
    }]
} 
```

* Go into Public access and turn on the 1st 3.

* Create another bucket (for staging) and copy settings from the previous Bucket. Change the Public access to none, add the permission and change back the public access to top 3.

# Elastic BeanStalk (EBS)
* Used for deploying and scaling web applications and server developed with Java.
* Create -> Set name -> Select Docker as platform.
* Under Configuration -> Capacity, set environment type to Single Instance instead of Load Balance.
* Set processor to ARM instead of x86
* Create the Application.

Inside EBS, click the environment and click Configuration -> Software
* Add properties (Database)
Name:
```
ConnectionString__DefaultConnection
```
Value:
```
Server=<RDS Endpoint>;Database=<Database name in RDS>;User Id=postgres;Password=<password created during RDS>
```
* Auth0
Name: Auth0__domain
Value: (copy domain from Backend Application)

Name: Auth0__Audience
Value: (Copy from Backend API)

Name: Auth0__TokenRedirectUrl
Value: (Copy from Backend, callback URLs)

# EC2

* Under Network & security, select security group:
* copy Name: *project*-env's security group id
* Open security group name: projectdev
* Edit Inbound rules, add rule and paste the security group id under source, and change Type to PostgreSQL

# CI/CD (AWS Code Pipeline)
* Prior to using the code pipeline, a new s3 bucket will need to be created to store artifacts while being deployed. Keep this bucket unblocked. (this may not be needed as there is now an option for "Default Location" under pipeline creation.  Ensure ACLs are enabled.
* Under code pipeline:  Create Pipeline. Since we have created an S3 for the artifact, we'll have to go into advanced settings and select a custom location for our Artifact store, select the S3 bucket from the dropdown. 
Note: Multiple pipelines can be created for different purposes (ie. Dev, Staging, prod environemnt).

* Set the code source stage (ie. github).
* Need to install AWS Connector for GitHub in github so it'll know it'll be referencing the AWS account. 
* Only select Repository (choose the correct repository)

Build:
* Set AWS CodeBuild
* Create Project
* Ser Ubuntu as Operating System.
* Set Runtime as standard
* turn on Enable docker images.

* Under Additional COnfiguration, add environment variable.
1. AWS_DEFAULT_REGION / ca-central-1
1. AWS_ACCOUNT_ID / *add account id from top right*

* BuildSpec file: <Name of the project in root folder>/buildspec.yml

* Choose deployment provider (ie Elastic Beanstalk)

## On IAM
* This deploy will fail, but proceed to IAM and select the Role which was created during CodePipeline (Projectname-dev)
* Click on this role, and select Attach Policy, then Create Policy. 
* Under Service, select a Service that is used for the docker container, in this case, it'll be Elastic Container Registry.
* Actions: Choose which actions will be allowed (or can use the JSON tab)
On JSON tab:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid":"VisualEditor0",
            "Effect":"Allow",
            "Action":[
                "ecr:CompleteLayerUpload",
                "ecr:UploadlayerPart",
                "ecr:InitiateLayerUpload",
                "ecr:BatchCheckLayerAvailability",
                "ecr:PutImage"
            ],
            "Resource":"arn:aws:ecr:ca-central-1:<Account ID>:repository/<ecr resource>"
        },
        {
            "Sid":"VisualEditor1",
            "Effect":"Allow",
            "Action":"ecr:GetAuthorizationToken",
            "Resource":"*"
        }
        ]
}
```
* Save the policy and give it a name (projectname-ecr)

* Attach the created policy to the previous role.

Another policy is needed to give CodeBuild access to the S3 bucket we created.
* Select S3 for service
* Actions:
* * Read -> GetObject
* * Read -> GetBucketAcl
* * Read -> GetBucketLocation
* * Read -> GetObjectVersion

Under Resource,
* Add ARN under GetBucketLocation (s3 bucket for deployment)
* Add ARN under GetObjectVersion (s3 bucket for deployment and any object)
* Give the policy a name (projectname-s3)
* Create and attach the policy

## In S3
* Go into the deploy s3, and block all public access

## In Project (Visual Studio)
* Create a new item (text) inside Solution and name it buildspec.yml and add the following code
```
version: 0.2

phases:
  pre_build:
    commands:
       - echo logging in to Amazon ECR ...
       - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
  build:
    commands:
       - echo Build started on `date`
       - echo Building the Docker image ...
       - cd MarketPlaceForYou
       - docker build -t marketforyou:api -f ./MarketPlaceForYou.Api/Dockerfile .
       - docker tag marketforyou:api $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/marketplaceforyou:api
  post_build:
    commands:
       - echo Build completed on `date`
       - echo Pushing the Docker image ...
       - docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/marketforyou:api
       - cp Dockerrun.aws.json ../Dockerrun.aws.json
artifacts:
  files: Dockerrun.aws.jason
```
* Create a textfile called Dockerrun.aws.json and add the following code to it. 
```
{
  "AWSEBDockerrunVersion": "1",
  "Image": {
    "Name": "<AWS Account ID>.dkr.ecr.ca-central-1.amazonaws,com/gameswap.api",
    "Update": "true"
  },
  "Ports": [
    {
      "ContainerPort": "80",
      "HostPort": "80"
    }
  ]
}
```



