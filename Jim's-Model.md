### Jim's Model

State Data

Person
1. State
* Uninfected (vulnerable)
* Infected
* Shedding volume (none, some, a lot, really a lot?)
* Recovered
* Dead
* Implementation detail - Some of these are computable from time of infection
2. Location (required to model droplet transmission)

Room

1. Size
2. Ventilation level
3. List of Persons in the room
4. Infection level


***

Transition functions

Note:  This must be invariant with respect to delta T not least because animation steps are not guaranteed to be constant

Room infection level
* Rises over time depending on shedders
* Declines over time depending on ventilation

Person infection
* Probability constant per unit time in the presence of spreaders (droplets)
* Probability is a function of Room infection level, also per unit time (aerosols and fomites)






