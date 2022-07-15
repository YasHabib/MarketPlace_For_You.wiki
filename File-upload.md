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

* Under EBS -> Configuration -> Software Add the staging s3 bucket and region as environment variable
Name: 
```
AWS__ImageBucket
```
```
AWS__Region
```
Value
```
**Staging bucket name***
```
```
ca-central-1
```
# In your local device
* Into the code project, create a .aws folder.
* Create a "credentials" file (ensure to turn on extension so you can remove .txt extension)
* Add the file to your solution by right-clicking Solution and Add -> Existing Item
* Open credential and add the following:
```
[default]
aws_access_key_id = ************
aws_secret_access_key = ******************************
```
* Add this to gitignore
```
**/.aws
```
* check by doing git status, if the file does not show up, then it worked under git ignore. 
# In your code
## In Models
* Create a folder under View Model related to the file upload.
* Create an Entity class with properties (Ie ID, url, Name etc)
* Create a .cs file that will be related to viewing the result of the uploaded file (ie. the Id or the file name)
## In .API
* Add an empty API controller and add the following if you want to have file name as a return.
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

## In docker-compose.yml
* Under environment for services:
```
      - AWS__ImageBucket = marketforyou-yh
      - AWS__Region=ca-central-1
```
* Under Services:
```
    volumes:
      - .aws:/root/.aws
```

## In Repository
* Create Interface and Class
* * Inside Interface, use simple CRUD (unless otherwise needed)
```
        void Create(Upload entity);
        Task<Upload> GetById(Guid Id);
        Task<List<Upload>> GetAll();
        void Update(Upload entity);
        void Delete(Upload entity);
```
* * Create a repo class that inherits from the interface
* Add dBSet in DBContext
* Run migration
* Update UNIT OF WORK

## In Service
* Create Interface and service class
* * In interface
```
        Task<List<UploadResultVM>> UploadFiles(List<IFormFile> files);
```
* * In Service class
* Add the following
```
 private readonly IUnitOfWork _uow;
        private readonly IConfiguration _config;

        public UploadService(IUnitOfWork uow, IConfiguration config)
        {
            _uow = uow;
            _config = config;
        }

        public async Task<List<UploadResultVM>> UploadFiles(List<IFormFile> files)
        {
            var results = new List<UploadResultVM>();

            //Iterate over all files
            foreach(var file in files)
            {
                var newId = Guid.NewGuid(); //This will create a new Guid for each file uploaded, even if its the same file.
                var bucket = _config.GetSection("AWS").GetValue<string>("ImageBucket");
                var region = _config.GetSection("AWS").GetValue<string>("Region");

                //perform the upload
                using (var memoryStream = new MemoryStream())//This will use it and dispose it right after, hence why "using" is used here instead of up top. 
                {
                    await file.CopyToAsync(memoryStream);

                    //upload the file
                    var s3Client = new AmazonS3Client(Amazon.RegionEndpoint.GetBySystemName(region));
                    var fileTransfer = new TransferUtility(s3Client);
                    await fileTransfer.UploadAsync(memoryStream, bucket, newId.ToString());

                }
                //store the file info for reference by other entities
                _uow.Uploads.Create(new Upload
                {
                    Id = newId,
                    Url = $"https://{bucket}.s3.{region}.amazonaws.com/{newId}"
                });
                await _uow.SaveAsync();

                //build our response object
                results.Add(new UploadResultVM{
                    Id = newId
                });

            }
            return results;
        }
```
* Add dependency to Program.cs

## Inside API Controller
* Replace the older code under API to the follownig
```
            var results = await _uploadService.UploadFiles(Request.Form.Files.ToList());
```
* If need to check file types
```
            var supportedTypes = new[] { ".png", ".jpeg", ".jpg", ".gif" };
            var uploadExtensions = Request.Form.Files.Select(i => System.IO.Path.GetExtension(i.FileName));
            var mismatchFound = uploadExtensions.Any(i => !supportedTypes.Contains(i));
            if (mismatchFound)
                return BadRequest("Uploaded file(s) are not a valid accepted type, please upload a png, jpeg, jpg or gif file");
```

# On Postman
* set the API to Form data and select from Text to File.

