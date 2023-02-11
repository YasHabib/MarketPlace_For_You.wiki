* Authentication: Who the person is (ie. email and password)
* Authorization: The person who is authenticated is authorized to access the information. 

* Access token: Has expiration and anyone can access the system as long as the access token is not expired. They are generated when a user is created so they are recorded. 
* Refresh token: This is used to request a new access token and has a much longer expiration token. They can be disabled and are not recorded. Rotation is different as every time it'll give the user a refresh token and an access token. 

# Auth0
* Create a Tenant (top right)
* Create API (Under Application)
* From settings, turn on RBAC (Role-based authentication control) and Add permissions in the access token.

**Create web application**
* Single page application (React)
* Change settings: Turn off Refresh Token Rotation (optional)
* Create Backend Application and associate it with Backend API
* In settings, add callback URLs (http://localhost:#####) Can be separated by a comma. ##### is the url with port 80.
* add Allowed Web Origins if needed (ie. Godaddy's domain)
* Add authorization Code under Advanced Settings/Grand Types and deselect client credentials and select implicit


**Auth Pipeline**
* Add a rule: Add Empty Rule

```
function (user, context, callback) {
	const assignRoles = (context.authorization || {}).roles;
  const accessTokenClaims = context.accessToken || {};
  
  accessTokenClaims["http://schemas.marketforyou.com/roles"]=assignRoles;
  return callback(null, user, context);
}
```

**User Management**
* Add roles
* Create User

To test out your login cred, go to "Getting Started" and select Try It Out. Copy the "code=" in URL and use it for the access token.

# In your code:

* docker compose: Under Services, add Environments after ports:

```
      - Auth0__Domain=https://*domain for backend application*
      - Auth0__Audience=http://*backend api identifier url*
      - Auth0__TokenRedirectUrl=http://localhost:35### //port with :80
```
* Add dependency: JwtBearer

**On Progeam.cs**

Add the following lines inside ConfigurationService

```   
//setup authentication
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
    builder.Services.AddControllers();
```


Add the following in ConfigurePipeline:
```
if (!app.Environment.IsProduction()) //if the app is not in production environment
    {
        app.UseDefaultFiles();
        app.UseStaticFiles();
    }

app.UseAuthentication();
```

* Add "wwwroot" folder in Api project
* Add a Code File (index.html) in wwwroot

Copy the following to index.html
```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Website</title>
    <style>
        div.wrapper {
            width: 100%;
            color: blue;
            overflow-wrap: anywhere;
            border: 1px solid blue;
        }

            div.wrapper p {
                margin: 10px;
            }

        button {
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <h1 id="title"></h1>
    <div class="wrapper">
        <p id="result"></p>
    </div>
    <button id="copyButton">Copy to Clipboard</button>

    <script>
        // Get references to the updatable elements
        const titleElement = document.getElementById("title");
        const resultElement = document.getElementById("result");

        // Parse the important parameters out of the url
        const url = window.location.href;
        let params;

        if (url.includes("access_token")) {
            const splitUrl = window.location.href.split("#");
            const urlSearchParams = new URLSearchParams(splitUrl[1]);
            params = Object.fromEntries(urlSearchParams.entries());
        } else {
            const urlSearchParams = new URLSearchParams(window.location.search);
            params = Object.fromEntries(urlSearchParams.entries());
        }

        // Update the title and result elements with the appropriate information based on the content of the url
        if (params.access_token) {
            titleElement.innerHTML = "Access Token";
            resultElement.innerHTML = params.access_token;
        } else {
            titleElement.innerHTML = "Auth Code";
            resultElement.innerHTML = params.code;
        }

        // Setup the copy button event to copy the content of the result element to the clipboard
        document.getElementById("copyButton").addEventListener('click', function copyToClipboard() {
            var data = [new ClipboardItem({ "text/plain": new Blob([resultElement.innerHTML], { type: "text/plain" }) })];
            navigator.clipboard.write(data).then(function () {
                console.log("Copied to clipboard successfully!");
            }, function () {
                console.error("Unable to write to clipboard. :-(");
            });
        });
    </script>
</body>
</html>
```
* Run Docker Compose
* On Web browser, use this url:

```
https://<application domain recorded earlier>/authorize?audience=<backend identifier>&scope=profile%20email%20openid&response_type=token&client_id=<backend client id recoeded earlier>&redirect_url=http://localhost:35###
```
```
https://marketforyou-upgrade.us.auth0.com/authorize?audience=http://marketforyou.com&scope=profile%20email%20openid&response_type=token&client_id=PcvmnhwQPU55UGLKwEceHsS41UR34EH5&redirect_url=http://localhost:35010
```
