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

# Unit Of Work








