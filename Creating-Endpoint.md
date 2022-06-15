* Start the application as ASP.NETCoreWebAPI template
* Create ViewModel (see ProjectName.Models)
* Create Entity (see ProjectName.Models)
* Create ApplicationDbContext (see ProjectName.Repositories)
* Create Interfaces (with functionality's name) and classes (with implementation) in Repository layer (see Projectname.Repositories)
* Create UnitOfWork and IUnitOfWork in the repository (see Projectname.Repositories). NOTE: Only one UnitOfWork and IUnitOfWork will be required.
* CreateInterface and implementation class under the service layer (See ProjectName.Services)

# Postman
* Create a workspace (A wrapper of all the work to do): Naming convention: ProjectName
* Set project as personal or Team
## Environment 
* Name: Local or Staging
* Add variable: url, initial value: http://localhost:34000/api, current value: http://localhost34000/api
* To select environment, click "Envirnment" and select local

## Collection
* Groups together with the requests for large projects
* Create Collection: (name, ie local or Staging)
* Create Folder (right-click on Local,name: Postman)
* Create Get request: http://localhost:34000/api/postman - Should receive a success message (dummy data), url can be changed by the variable in environment
* Save by entering a name

## Auth
* Add new folder called Auth
* Add new request by right-clicking the folder, name that request
* Add URL: {{url}}/auth//token?authCode=**<code>**
* Click send and get the access token
* 

