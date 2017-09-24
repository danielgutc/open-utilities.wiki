Derived Usages can be classified attending to:
* The source used to calculate them.
* Strategy followed to calculate the DU for a period. 

Derived Usages classification attending to the source data used for the calculation:
* Regular derived usages, based on measured or calculated readings and last DU calculation.
* Non-regular derived usages, based on other derived usages.

Derived Usages classification attending to the calculation strategy is:
* Delta DU, allows determine amount of utility consumed in a period. 
* Maximum value, allows determine maximum value in a period.
* Formula operation give specific input values, allows calculate relations between DUs belonging to the same Usage Point or related ones.

Further sections describes all kind of derived usages that the system can calculate, although the system design allows adding new type of them in a flexible fashion.

# Common Utilities Derived Usages
## Consumption Derived Usage
It calculates delta values between 2 readings or last DU value and most suitable reading.
This type of DU is calculated using [delta value DU](OU-Processing#delta-value).
## Maximum Value
This type of DU is calculated using [maximum value DU](OU-Processing#maximum-value).
## Virtual Value 
This type of DU is calculated using [formula value DU](OU-Processing#formula-value).
# Energy Related Derived Usages
## Active/Reactive Consumption
This type of DU is calculated using [delta value DU](OU-Processing#delta-value).
## Maximum power demand
This type of DU is calculated using [maximum value DU](OU-Processing#maximum-value).
## Technical Losses 
This type of DU is calculated using [formula value DU](OU-Processing#formula-value).
## Sub-consumption 
This type of DU is calculated using [formula value DU](OU-Processing#formula-value).
## CosFi
This type of DU is calculated using [formula value DU](OU-Processing#formula-value).