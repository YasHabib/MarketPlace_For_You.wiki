# Program.cs

* Setup low-level functionalities:

`
void ConfigureHost(ConfigureHostBuilder host)
{
}
`
* Setup services (ie. Db services): (Configuring application)


`void ConfigureServices(WebApplicationBuilder builder)

{
    //Setup the database using the ApplicationDbContext
    builder.Services.AddDbContext<ApplicationDbContext>(options =>
        options.UseNpgsql( //connect to postgres db
            builder.Configuration.GetConnectionString("DefaultConnection"),
            npgsqlOptions =>
            {
                //configure what project we want to store our Code-First Migration in
                npgsqlOptions.MigrationsAssembly("GameSwap.Repositories");
            }
        ));
    builder.Services.AddControllers();`

* Note: Add interfaces to repositories (unit of work) and services before adding dependencies.
    //Setup dependency injection
    `builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
    builder.Services.AddScoped<IGameService, GameService>();
}`

* Setup HTTP request/response pipeline: (Gets used when the application is running ie APIs)


   * `void ConfigurePipeline(WebApplication app)
{
    
    app.UseHttpsRedirection(); //This will redirect to https if the request is from http

    app.UseAuthorization(); //is the user allowed to use the particular endpoint?

    app.MapControllers();
}`

* Execute DB migration:

   * `void ExecuteMigrations(WebApplication app)
{
    using (var scope = app.Services.CreateScope())
    {
        var services = scope.ServiceProvider;
        var context = services.GetRequiredService<ApplicationDbContext>();
        context.Database.Migrate();
    }
}`

* WebApplicationBuilder Instance (used to do low-level configuration and to start the application)

`var builder = WebApplication.CreateBuilder(args);`

* Setup the application:

`ConfigureHost(builder.Host);
ConfigureServices(builder);
var app = builder.Build();`

* Setup HTTP Pipeline:

`ConfigurePipeline(app);
app.Run();`


# On appsettings.json: 
* Add the following code snippet

  "ConnectionStrings": {
    "DefaultConnection": "ConnectionStrings__DefaultConnection=Server=localhost; Port=*port ##### from projectname.db from docker-compose*; Database=*dbname from docker-compose*; User Id=*user name from docker-compose*; password=*db password from docker-compose*"
}

# Adding Controller
* Controller folder -> Add -> Controller -> API -> API Controller - Empty
* Naming Convention: ProjectNameController.cs

* Call service interface. ie 

```
private readonly IUserService _gameService;
```

* Create Constructor. ie

````
       public MKPFYController(IUserService userService)
        {
            _userService = userService;
        }
```

* Create Endpoint. ie 

```
        public async Task<ActionResult<UsersEntity>> Update([FromBody] UserUpdateVM data)
        {
            try
            {
                // Update Game entity from the service
                var result = await _userService.Update(data);

                // Return a 200 response with the GameVM
                return Ok(result);
            }
            catch (DbUpdateException)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Unable to contact the database" });
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }
```


