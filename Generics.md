# In Models
* Create a base class inside Entities folder ie. 
```
    public class BaseEntity<Tid>
    {
        [Key]
        public Tid Id { get; set; }
    }
```

* Go into all Entity class and inherit the BaseEntity<*type of the parameter*>
* Create an interface folder under Entities
* Name the interface (ie IDated) which will be used for any repetative property such as Created Date, and inherit that interface to that class.

# In repository
* Create another base class for CRUD operations
* Copy all CRUD operations (Create, GetAll, GetById, Update, Delete) except for DBContext
```
    public class BaseRepository<TEntity, TId, TDbContext> : IBaseRepository<TEntity, TId>
        where TEntity : notnull, BaseEntity<TId>
        where TDbContext : notnull, DbContext
        where TId : notnull
    {
        protected DbSet<TEntity> _entityDbSet;

        public BaseRepository(TDbContext context)
        {
            _entityDbSet = context.Set<TEntity>();
        }

        public void Create(TEntity entity)
        {
            //Adding created date
            if (ImplementsInterface<IDated>())
                (entity as IDated).Created = DateTime.UtcNow;
            _entityDbSet.Add(entity);
        }
        public async Task<TEntity> GetById(TId id)
        {
            var result = await _entityDbSet.FirstAsync(item => item.Id.Equals(id));

            return result;
        }
        public async Task<List<TEntity>> GetAll()
        {
            var results = await _entityDbSet.ToListAsync();
            return results;
        }
        public void Update(TEntity entity)
        {
            _entityDbSet.Update(entity);
        }
        public void Delete(TEntity entity)
        {
            _entityDbSet.Remove(entity);
        }

        protected bool ImplementsInterface<TInterface>()
        {
            return typeof(TEntity).GetInterfaces().Contains(typeof(TInterface));    
        }
    }
```

* If you want to have a CRUD Operation which will do query work, add this as a parameter (Func<IQueryable<TEntity>, IQueryable<TEntity>>? queryFunction = null)

ie
```
        public async Task<List<TEntity>> GetAll(Func<IQueryable<TEntity>, IQueryable<TEntity>>? queryFunction = null)
        {
            var results = await _entityDbSet.ToListAsync();
            return results;
        }
```
* Create a Base Interface under Repository
```
    public interface IBaseRepository<TEntity, TId>
    {
        void Create(TEntity entity);
        Task<TEntity> GetById(TId id);
        Task<List<TEntity>> GetAll();
        void Update(TEntity entity);
        void Delete(TEntity entity);
    }
```
* Go into each repository class and inherit from this 
```
BaseRepository<Listing, Guid, MKPFYDbContext>, IListingRepository
```
and Remove the code below as DBclass will be inherited

"        private readonly MKPFYDbContext _context;

        public ListingRepository(MKPFYDbContext context)
        {
            _context = context;
        }
"
and replace it with this
```
        public ListingRepository(MKPFYDbContext context)
            :base(context)
        {
        }
```
* In repository interface, inherit IBaseRepository<EntityName, IdType>
* Remove all from repo interfaces as generics also applies to inheritance 

