# Folders structure
* Entity (Models that represent the data in the database)
* ViewModels (Data going in and out of API, ie. user input and static display)

# Dependencies 
* Not dependent on any projects.

# Create View Models
* Naming convention: nameVM
* Structure: 
   * [Required] (if required)
   * Property: public *data type* *name* {get;set;}

# Create Entity
* Structure:
   * Empty Constructor (Depends on the entity)
   * Constructor
   * [Key] (primary key) or [Required] (if required)
   * Property: public *data type* *name* {get;set;}

