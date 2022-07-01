* Add SwashBuckle.AspNetCore NuGet Package dependency to API and Models project.
* Open properties for Models and Api project -> Build -> Output, check on Generate a file containing API documentation and leave the XML documentation file path to default location. 

* In Program.cs, add the following line of code (after Service.AddAuthentication)
```
    builder.Services.AddSwaggerGen(options =>
    {
        options.SwaggerDoc("v1", new OpenApiInfo { Title = "MarketForYou API", Version = "V1" });

        var apiXmlFile = Path.Combine(AppContext.BaseDirectory, "MarketPlaceForYou.Api.xml");
        var modelsXmlFile = Path.Combine(AppContext.BaseDirectory, "MarketPlaceForYou.Models.xml");
        options.IncludeXmlComments(apiXmlFile);
        options.IncludeXmlComments(modelsXmlFile);
    });
```

* Under ConfigurePipeline, inside the If app is not in the production environment statement.
The following will be to make swagger.json file available.
```
        app.UseSwagger();
```

The following will enable swagger UI
```
        app.UseSwaggerUI(c =>
        {
            c.SwaggerEndpoint("/swagger/v1/swagger.json", "MarketForYou V1");
        });
```
Swagger can be tested by using the following code (change Localhost to the URL being used)
```
http://localhost:35010/swagger/v1/swagger.json
```
http://marketforyouyh-env.eba-fqgiudi2.ca-central-1.elasticbeanstalk.com/swagger/v1/swagger.json

To view Swagger UI:

```
http://localhost:35010/swagger/index.html

```

# Commenting Swagger API

Use /// on top of the API call inside the controller to input details about the API.
* Summary: What is this API doing
* Returns: What is the API returning
* Response: Usually a code that tells the front-end user what to look for, ie 200 and 401.

# SwashBuckle
* Create a folder inside API project and name it Swashbuckle. 
* Create a class under SwashBuckle and name it AuthHeaderOperationFilter
* Add inheritance from IOperationFilter
Your Class should look like this with the code:
```
    public class AuthHeaderOperationFilter: IOperationFilter
    {
        public void Apply(OpenApiOperation operation, OperationFilterContext context)
        {
            // Only authorize the endpoint if it has an Authorize attribute
            if (context.MethodInfo.DeclaringType == null)
                return;
            var isAuthorized = context.MethodInfo.DeclaringType.GetCustomAttributes(true).OfType<AuthorizeAttribute>().Any() ||
                               context.MethodInfo.GetCustomAttributes(true).OfType<AuthorizeAttribute>().Any();
            if (!isAuthorized) return;

            // Add the Access Token parameter to the endpoint documentation
            if (operation.Security == null)
                operation.Security = new List<OpenApiSecurityRequirement>();

            var scheme = new OpenApiSecurityScheme { Reference = new OpenApiReference { Type = ReferenceType.SecurityScheme, Id = "bearer" } };
            operation.Security.Add(new OpenApiSecurityRequirement
            {
                [scheme] = new List<string>()
            });
        }
    }
```

Once this is added, add the following code inside of program.cs/AddSwaggerGen
```
        options.AddSecurityDefinition("bearer", new OpenApiSecurityScheme
        {
            Type = SecuritySchemeType.Http,
            BearerFormat = "JWT",
            In = ParameterLocation.Header,
            Scheme = "bearer"
        });
```