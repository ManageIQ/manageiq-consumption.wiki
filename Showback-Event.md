# Showback event

*Showback event*: unique per resource (VM, pod, service, etc). Acts as a metrics rollups per resource, getting all the information needed for chargeback. Once the *Showback Event* is updated, we don't need to go back to C&U or inventory data.

Showback events are created based on the inventory, and updated depending on inventory + C&U data.
Events are updated independently of rating, so they should always reflect up to date information.

Getting inventory allows us to charge for resources that have no c&u data, including those that don't exist in the database (i.e. set up fees). 