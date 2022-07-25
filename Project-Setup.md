# CLI
* Create a repo on Github/GitLab.
* Copy HTML code from the repository.
* Open PowerShell or a CLI.
* Navigate to a folder where you would like to clone the repository (by using cd)
* Use the command 
```git clone *repository HTML link*```
* Change the branch from the main to a different branch 
```git checkout -b *branch name*```
* Add gitignore 
```dotnet new gitignore```
Note: You will need .net CLI for this which is usually downloaded automatically with the newer .net version. 
* Use the command "ls" to see if the files have been added. 
* Add the following command at the end of .gitignore (open using notepad)
```
##
## Docker Compose
##
docker-compose.override.yml
```

* To add: `git add .`
* To view status: `git status`
* To commit: `git commit -m *comment*`
* To push: `git push origin *branch name*`

# IDE(VS)
* Use ASP.NET Core Web API
* Naming convention PascelCase.Api
* Select the directory of the project
* Change solution name by removing .Api from it.
* Add docker (if not already added) by right-clicking Api project -> Add -> Docker Support
* Remove WeatherForecast.cs and WeatherForecastController
* Open properties of the Api -> Debug -> General -> Open debug launch profiles UI -> Uncheck Launch Browser and remove any WeatherForecast Url

## Create Projects
* Create projects by right-clicking solution, add -> project (Class Library)
* List of projects to be created: Models, Repositories, Services with PascalCase project name. 

### Dependencies
* ProjectName.Api will be dependent on Models and Services
* ProjectName.Services will be dependent on Models and Repositories
* ProjectName.Repositories will be dependent on Models

# Adding Docker Compose
* Right-Click ProjectName.Api -> Add -> Container Orchestrator Support
* Update docker-compose.yml

```
version: '3.4'

services:
  marketplaceforyou.api:
    image: ${DOCKER_REGISTRY-}marketplaceforyouapi
    container_name: "marketplaceforyou.api"
    build:
      context: .
      dockerfile: MarketPlaceForYou.Api/Dockerfile
    ports: 
      - '35010:80'
      - '35020:443'  //Use different port numbers
```
# NuGet packages
* ProjectName -> Dependencies -> Manage NuGet package
* ProjectName.Api: 
   * Npgsql.EntityFrameworkCore.PostgreSQL
   * EntityFrameworkCore.Design
* ProjectName.Repositories
   * Npgsql.EntityFrameworkCore.PostgreSQL
   * MicrosoftEntityFrameworkCore.Tools
 


