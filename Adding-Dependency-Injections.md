* 

* Program.cs -> ConfigureServices method
* Add:

`    builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
    builder.Services.AddScoped<IUserService, UserService>();`


* Note: Add dependency injections for any additional interface or class in service layer.