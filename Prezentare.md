* Organizare state

https://redux.js.org/faq/organizing-state
1. ce salvez in Redux, ce salvez in state-ul componentei
2. Reguli pentru a stabili ce tipuri de date sa pun in Redux

> Do other parts of the application care about this data?
> Do you need to be able to create further derived data based on this original data?
> Is the same data being used to drive multiple components?
> Is there value to you in being able to restore this state to a given point in time (ie, time travel debugging)?
> Do you want to cache the data (ie, use what's in state if it's already there instead of re-requesting it)?
> Do you want to keep this data consistent while hot-reloading UI components (which may lose their internal state when swapped)?