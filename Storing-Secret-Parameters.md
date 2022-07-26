* It is essential to store Secret parameters such as API keys into a cloud server or somewhere else where they will not be accessible to everyone. 

# In AWS
* Go to Parameter Store under System manager
* Create Parameter
* Under Name: /Live/Development OR Staging/*NAME*/*Name*

* Create a policy under IAM
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid":"VisualEditor0",
            "Effect":"Allow",
            "Action":[
                "ssm:GetParametersByPath"
                ],
                "Resource":"arn:aws:ssm:ca-central-1:<AccountID>:parameter/"
        }
    ]
}
```
* Add this policy to AWS-Elasticbeanstalk-ec2 role
* Go into User and select ProgrammaticUser and add the policy. 

* in EBS, create an environment variable called ASPNETCORE_ENVIRONMENT and value Staging


