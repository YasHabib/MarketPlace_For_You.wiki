# Program.cs

* Setup low-level functionalities:

`void ConfigureHost(ConfigureHostBuilder host)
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
    builder.Services.AddControllers();

    //Setup dependency injection
    builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
    builder.Services.AddScoped<IGameService, GameService>();
}`

* Setup HTTP request/response pipeline: (Gets used when the application is running ie APIs)


`void ConfigurePipeline(WebApplication app)
{
    
    //app.UseHttpsRedirection();

    app.UseAuthorization(); //is the user allowed to use the particular endpoint?

    app.MapControllers();
}`
