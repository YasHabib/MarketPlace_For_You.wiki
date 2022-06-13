# Folder Structure
* Repositories -> Interfaces

# Dependencies
* Models

# ApplicationDbContext 
Notes: 
* Application can be changed to something else (ie. UserDbContext). There can be multiple 
  DbContext depends on how many databases there are in the application. 
* ApplicationDbContext will be inheriting from DbContext (ie ApplicationDbContext:DbContext)
* This is a representation of the DB in the code, not for configuring the database. 

Constructor: 
`        public UserDbContext(DbContextOptions<UserDbContext> options) : base(options)
{
}`
* Constructor can house fluent API to conduct data annotations on the entity models
* Add the tables:
        `public DbSet<*tableName*> *veriable* => Set<*tableName*>();`

# Create Class and Interfaces
* These classes will be based on the functionalities of each entity
* Interfaces act like a "Contract" of the functionalities
* Class will have methods and functions
Naming conventions: IEntityRepository, EntityRepository
## Interfaces

* Interfaces have the main functionality but no detail regarding them. ie:
void update(UserInformation entity);
Task<List<Listing>> GetById(Guid Listing Id)  //Returning a list of listing by Id


# Unit Of Work








