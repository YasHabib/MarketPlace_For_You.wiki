# Folder Structure
* Services -> Interfaces

# Dependencies
* Models
* Repositories

# Interfaces
* Create Interfaces per entity (ie Users, Listings). Note: Interfaces will hold the same functions (without implementation) but with Async as the service layer will make async calls to SaveAsync. ie:

`Task<UserUpdateVM> Update(UserUpdateVM userUpdate);`

`Task<List<GameVM>> GetAll();`

`Task Delete(Guid id);`

# Implementation Class
* Inherit the Service layer's inheritance to this implementation class
* Make a private readonly call to UnitOfWork. ie

`private readonly IUnitOfWork _uow;`

* Create a class constructor with UnitOfWork as a parameter and set this equal to the IUnitOfWork for SaveAsync method.

`        public UserService (UnitOfWork uow)
        {
            _uow = uow;
        }`

* Create your implementation public async class. ie:

`        public async Task<List<GameVM>> GetAll()
        {
            // Get the Game entities from the repository
            var results = await _uow.Games.GetAll();

            // Build the GameVM view models to return to the client
            var models = results.Select(game => new GameVM(game)).ToList();

            // Return the GameVMs
            return models;
        }`

