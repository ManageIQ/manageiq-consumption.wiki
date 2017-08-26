# Showback Rate

A showback rate defines rate for a single measure in the data. Rates are not used individually, but as part of a [[Price plan|price-plan]]

## Types of rates:
- **Occurrence**: the rate is applied if it is present. For instance, 10 $ per month if the account is present. The rate can be prorated (variable) or always applied in full (fixed)
- **Duration**: the rate is applied depending on the duration of the event. Fixed rate will be prorated, variable rate will be calculated using the duration of the event as a modifier, using both the duration and the quantity of the input for variable rating. (i.e. A VM is rated based on the number of CPU that has been used while the VM was running 4€/hour/CPU)
- **Quantity**: the rate is applied depending on the quantity of the value per cycle, independently of the duration. For instance, MB downloaded. That is independent on the time that is needed to download those Mb.

## Rate modifiers:
- **Per time**: It is possible to define a rate per time (i.e. 5 $ per hour). It will be applied as many times as needed on the cycle
- **Per unit**: You can define the same rate as 24$/day or 1$/hour, to make this easier to understand.

Defining per unit or per time won't modify the rates, 24$/day and 1$/hour are exactly the same rate (if you don't take into account 28, 29, 30, 31 days in month).

- **Minimum step**: it defines the minimum amount considered. For instance, 1 b with a minimum step of 1MB will be considered as 1MB. Example: Red Hat rates are defined as x$ /year / par of sockets. Using 1 CPU per one month in a single socket 8 core CPU will be charged as 2 sockets one full year.
