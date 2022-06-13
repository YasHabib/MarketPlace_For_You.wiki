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
* Add interface repository property with customer getter and private setter. The reason for customer getter and setter is because if we create one without it, it'll always create a new repository even when we are just adding or updating it. This way it'll only add a new repository if it is empty and will update the existing repository in other cases instead of creating a new one. 

`        public IUserRepository Users
        {
            get
            {
                if (_userRepository == null)
                    _userRepository = new UserRepository(_context);
                return _userRepository;
            }
            private set
            {
                _userRepository = value; //A setter might not even needed so it can be removed.
            }
        }`

* A class constructor. ie.

`        public UnitOfWork(MKPFYDbContext context)
        {
            _context = context;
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







