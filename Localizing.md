* Add NuGet package under API project. Microsoft.Extensions.Localization

# In Program.cs
* Inside ConfigureServices
```
     builder.Services.AddLocalization(options => options.ResourcesPath = "Resources"); //This will put all localizations in Resources folder. (Folder needs to be created in API project)
```
* Add the following outside of any methods:
```

```