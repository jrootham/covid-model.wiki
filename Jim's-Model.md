### Jim's Model

State Data

Person
1. State
* Uninfected (vulnerable)
* Infected but not yet infectious
* Infected and infectious
* Shedding volume (none, some, a lot, really a lot?)
* Recovered
* Dead
* Implementation detail - Some of these are computable from time of infection
2. Location (required to model droplet transmission)

Room

1. Size
2. Ventilation level (air replacement per hour)
3. List of Persons in the room
4. Infection level (computed)


***

Transition functions

Note:  This must be invariant with respect to delta T not least because animation steps are not guaranteed to be constant

Room infection function
* Linear increase depending on spreading totals in the room divided by room size
* Negative exponential depending on ventilation

Person infection
* Probability constant per unit time in the presence of spreaders (droplets)
* Probability is the integral of the room infection function, also per unit time (aerosols and fomites)
* Both probabilities are scaled by delta T before application





