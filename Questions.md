* Do we need to have a UserAddVM as well? In terms of Update, a user can not update their email but how will email be captured or be added to the database when creating a user if we do not create a UserAddVM?

* Since email will not be updated, under UserUpdateViewModel should we be setting email as just get (read-only)?.

* For update, I assume there will be another Constructor in the main entity class under Models?

* Do we also need to have another constructor in the event a user did not enter their address, or having *not required* for address under VM should be sufficient?

* Is it recommended to create and push the work per Jira card/features into a different branch? ie Project_Setup branch for all project setup works, Listing branch for listing work.

* Confirm if this is how we add foreign key to entity.

* Tables not showing up in Dbeaver

* For UnitOfWork, if we have multiple repositories, do we just have to create a property with a custom getter and setter as we've removed repositories as parameters from the constructor?

* For Async Interface in service layer, should they always need to return a view model (ie. GameVM) or can it return an entity while the parameter is a viewmodel?

* Can we test out endpoint somehow before deployment to staging environment?
* Warnings in VS
