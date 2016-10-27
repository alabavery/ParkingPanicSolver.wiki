As explained in the [Arrangements page](https://github.com/alabavery/ParkingPanicSolver/wiki/Arrangements), Parking Panic can be thought of as a state machine in which each state is an arrangement of vehicles across the lot.  The machine has a fixed start state - the arrangement that starts the level - and continues until it reaches a state in which the 'hero' vehicle is exiting the lot.  Therefore, the central algorithm for ParkingPanicSolver begins at the first arrangement of the level and loops through a set of procedures until an arrangement in which the 'hero' vehicle is exiting is reached.

There are four basic steps in that set of procedures, each of which is characterized by some attempted movement of a vehicle.  If one of those steps is 'successful' then move to the next iteration of the loop.  'Success' requires that two criteria be met:

+ there is not another vehicle obstructing the attempted movement
+ the arrangement resulting from the attempted movement has not been visited before. 

The steps are as follows:

1. Try to move the 'hero' vehicle one square toward the exit.
2. Loop through the other vehicles.  Try to move each one square in any direction.
3. Try to move the 'hero' vehicle one square away from the exit.
4. Return to the previous arrangement (Success guaranteed - make an exception to the second 'success criterion' here).

The data structure used to implement this algorithm is a linked list that grows and shrinks as the algorithm runs.  Each node in the list represents a unique arrangement.  Each iteration through the four procedures above either creates the next node in the list (if one of the first three procedures is successful) or returns to the previous node in the list (if none of the first three procedures are successful).