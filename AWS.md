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
Name: Auth0_domain
Value: (copy domain from Backend Application)

Name: Auth0_Audience
Value: (Copy from Backend API)

Name: Auth0_TokenRedirectUrl
Value: (Copy from Backend, callback URLs)

# EC2

* Under Network & security, select security group:
* copy *project*-env's security group id
* Edit Inbound rules, add rule and paste the security group id under source, and change Type to PostgreSQL

# CI/CD


