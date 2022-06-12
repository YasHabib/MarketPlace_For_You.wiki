# General info
* If there are multiple developers, it is recommended to have one developer do the migration. 

# On docker-compose.yml
* Add the following text:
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

* Add the following lines at the end of projectname.api section.
    depends_on:
        - projectname.db

# Program.cs
* Made the changes to docker-compose-overrride.yml and program.cs (see Program.cs wiki)

# On Package Manager Console 
* Note: Do this after adding necessary codes to the program.cs and creating DbContext(s) in Repositories.

Add-Migration Initial -Context *ApplicationDbContext* -Project *ProjectName*.Repositories -StartupProject *ProjectName*.Api

* Note: StartupProject can be removed if the Default project is always set to *ProjectName*.Api

* Add ExecuteMigration to program.cs (see program.cs)



