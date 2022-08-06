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
* Copy all CRUD operations (Create, GetAll, GetById, Update, Delete)
* 

