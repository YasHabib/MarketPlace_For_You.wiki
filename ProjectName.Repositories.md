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

* Interfaces have the main functionality but no implementation. ie:
void update(UserInformation entity); //Not Async as the updates/adding will be in-memory representation
Task<List<Listing>> GetById(Guid Listing Id)  //Async: Returning a list of listing by Id

## Repository class

* A class will always inherit its interface to implement the function.
* This will refer to the Db context and will write/overwrite with the information so provided through the function (ie. Create/Update etc). ie:

`        public void Update(*entity class from VM where the changes are being made* entity)
        {
            _context.Add(entity);
        }`

#  IUnitOfWork

* Holds repository interfaces. ie: IUserRepository Users {get;}
* Save method: Task SaveAsync();

# Unit Of Work
* Allows users to do an operation once and save it instead of saving it after each increment of an operation. This will make changes sequentially in-memory representation of DB and apply them all at once (SaveAsync).

* Class inherits from Interface (just like every implementation class and their interfaces) and a IDisposable interface
* Add repository property with private setter. ie: `public IUserRepository Users { get; private set; }`
* A class constructor. ie.

`        public UnitOfWork(MKPFYDbContext context)
        {
            _context = context;
            Users = new UserRepository(context);
        }`

or 


`        public UnitOfWork(MKPFYDbContext context, IUserRepository users)
        {
            _context = context;
            Users = users;
        }`

* Add SaveAsync implementation (or anything else)

`        public async Task SaveAsync()
        {
            await _context.SaveChangesAsync();
        }`

* Add Dispose method.

`        public void Dispose()
        {
            _context.Dispose();
        }`







