# Showback Charge

[[Showback Events|showback-event]] are associated to 
[[Showback Pools|showback-pool]] through *ShowbackCharges*. That allows different charges for different pools (resources) independently of any other. As *ShowbackEvents* can be associated at the same time to different pools, we need a means to know the cost associated to the event in the pool (that basically depends on the price plan and the rates that are applicable).
This allows us to get a single event into different pools (i.e. user + group + tenant, or different groups or different tags or whatever), and get a charge associated to it.

For instance, a pod could be associated to a user with a price plan and to a group with a different price plan. Charge would tell us the costs calculated.

Also, having this allows us to know what is the cost so far, even if we don't update charges all the time, if we update it often, we can tell the user what is the cost accrued, without having to calculate it again, and thus being able to use those number in policies, reports, etc.