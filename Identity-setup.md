* Authentication: Who the person is (ie. email and password)
* Authorization: The person who is authenticated is authorized to access the information. 

* Access token: Has expiration and anyone can access the system as long as the access token is not expired. They are generated when a user is created so they are recorded. 
* Refresh token: This is used to request a new access token and has a much longer expiration token. They can be disabled and are not recorded. Rotation is different as every time it'll give the user a refresh token and an access token. 

# Auth0
* Create a Tenant (top right)
* Create API (Under Application)
* From settings, turn on RBAC (Role-based authentication control) and Add permissions in the access token.

** Create web application**
* Single page application (React)
* Change settings: Turn off Refresh Token Rotation (optional)
* Create Backend Application and associate it with Backend API
* In settings, add callback URLs (http://localhost:#####) Can be separated by a comma. 
* add Allowed Web Origins (ie. Godaddy's domain)
* Add authorization Code under Advanced Settings/Grand Types and deselect client credentials


**Auth Pipeline**
* Add a rule: Add Empty Rule

`function (user, context, callback) {
	const assignRoles = (context.authorization || {}).roles;
  const accessTokenClaims = context.accessToken || {};
  
  accessTokenClaims["http://schemas.marketforyou.com/roles"]=assignRoles;
  return callback(null, user, context);
}`

**User Management**
* Add roles
* Create User

To test out your login cred, go to "Getting Started" and select Try It Out. Copy the code in URL and use it for the access token.

# In your code:

* docker compose: Under Services, add Environments after ports:

`      - Auth0_domain=https://*domain for backend application*`
      `- Auth0_Audience=http://*backend api identifier url*`
      `- Auth0_TokenRedirectUrl=http://localhost:35###`

**On Progeam.cs**

Add the following lines inside ConfigurationService

`    //setup authentication
    builder.Services.AddAuthentication(options =>
    {
        options.DefaultScheme = jwtBearerDefaults.AuthenticationScheme;
    })
        .AddJwtBearer(options =>
        {
            options.Authority = builder.Configuration.GetSection("Auth0").GetValue<string>("Domain");
            options.Audience = builder.Configuration.GetSection("Auth0").GetValue<string>("Audience");
            options.TokenValidationParameters = new TokenValidationParameters
            {
                RoleClaimType = "http://schemas.marketforyou.com/roles"
            };

        });
    builder.Services.AddControllers();`


Add the following in ConfigurePipeline:
`    app.UseAuthentication();
`