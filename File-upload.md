Two approaches:
* Upload 1st (Base 64 encoding): Uploads a file 1st with a file id and associate it with an entity.
* Create the listing and pass on the listing id to the image being uploaded. This will upload the file and attach it to the listing.

# AWS
* In IAM, create the following policy and add it to a programmatic user, or go into programmatic user and create a policy.
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect":"Allow",
            "Action":[
                "s3:PutObject",
                "s3:PutObjectAcl",
                "s3:GetObject",
                "s3:GetObjectACL",
                "s3:DeleteObject"
                ],
                "Resource":[
                    "arn:aws:s3:::marketforyou-yh.*/*",* 
                    "arn:aws:s3:::marketforyou-yh-staging.*/*"
                    ]
        }]
}
```

# In your code
## In Models
* Create a folder under View Model related to the file upload.
* Create a .cs file that will be related to viewing the result of the uploaded file (ie. the Id or the file name)
* Add an empty API controller
```
         public async Task<ActionResult<List<UploadResultVM>>> UploadImages()
        {
            var results = new List<UploadResultVM>();

            //iterate over each files
            foreach(var file in Request.Form.Files)
            {
                //build the response object
                results.Add(new UploadResultVM
                {
                    FileName = file.FileName
                });
            }
            return Ok(results);
        }
```
OR with LINQ
```
        public async Task<ActionResult<List<UploadResultVM>>> UploadImages()
        {
            var results = Request.Form.Files.Select(file => new UploadResultVM { FileName = file.FileName }); //with LINQ

            return Ok(results);
        }
```
## In service layer
* Install AWSSDK.S3 NuGet Package manager

## In docker_compose.yml
* Under environment for services:
```
      - AWS__ImageBucket = marketforyou-yh
      - AWS__Region=ca-central-1
```


# On Postman
* set the API to Form data and select from Text to File.