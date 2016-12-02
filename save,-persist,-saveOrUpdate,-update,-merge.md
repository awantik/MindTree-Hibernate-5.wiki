###save
* Used to save entity in database
* If we use this without transaction & we have cascading between entities, then only primary key gets save unless we flush the session.
* We should not use save outside transaction boundaries.
* save() method returns generated id immediately, this is possible because primary object is saved as soon as save method is invokes
* If there are other objects mapped to the primary object, they gets saved at the time of committing transaction.
* For the objects in persistent state, save updates the data through update query. This happens when tx.commit() is done.
* save() load entity object to persistent context.

###persist
* Similar to save() & adds entity object to persistent context.
* Persist itself takes care of cascaded objects
* Persist doesn't return anything, persist object is used to get generated identifier.

###saveOrUpdate
* 
 
  
