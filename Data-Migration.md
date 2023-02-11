# General info
* If there are multiple developers, it is recommended to have one developer do the migration. 

# On docker-compose.yml
* Add the following text:
```
    projectname.db:
    restart: on-failure
    image: "*docker db image from docker hub*"
    container_name: "projectname.db"
    environment: (might be depended on the docker image, this is for postgres)
    - *insert db name* 
    - *username* 
    - *password*
   volumes:
    - projectname-db:/var/lib/postgresql/data **for postgres**
    ports:
    - "XXXXX:5432"

volumes:
    projectname-db:
```
* Add the following lines at the end of projectname.api section.
```
    depends_on:
        - projectname.db
```
# On docker-compose-override.yml
* Volume section at the bottom can be removed
* ASPNETCORE_URLS can be removed
* Add the following under environment

```
     - ConnectionStrings__DefaultConnection=Server=projectname.db;Database=*dbname from docker-compose*;User Id=*user name from docker-compose*;password=*db password from docker-compose
```

# Program.cs
* Made the changes to program.cs and appsettings.json (see Program.cs wiki)

# On Package Manager Console 
* Note: Do this after adding necessary codes to the program.cs and creating DbContext(s) in Repositories.

```
Add-Migration Initial -Context *ApplicationDbContext* -Project *ProjectName*.Repositories -StartupProject *ProjectName*.Api
```

* Note: StartupProject can be removed if the Default project is always set to *ProjectName*.Api

* Add ExecuteMigration to program.cs (see program.cs)

* Run Docker Compose

# Remove Migration
```
Remove-Migration -Context MKPFYDbContext -Project MarketPlaceForYou.Repositories -StartupProject MarketPlaceForYou.Api
```
# Update Migration
```
Update-Database -verbose -startupproject MarketPlaceForYou.Api
```

