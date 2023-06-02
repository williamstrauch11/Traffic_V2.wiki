Passive functions happening every (t) seconds.
	- t ~ 0.1

VISION:
	
1. Vision Script
    1. This script takes the instructions from last frame for where to look, and it returns the data it sees.
2. Vision Data Management Script
    1. This script stores the data that we gather from our vision. It also has update timers on the data, so we can see how new it is. 



BRAIN:

- Input: 
    - Positional data of other cars from the in the Vision Data Management Script
    - Positional data of our car 
- Output: 
    - Vision request for next t
    - Directional request for this t, sent to the Movement Manager Script
    - Acceleration status:
        - Whether we are following a car or not. (If so, which one)



MOVEMENT DIRECTION:
	
- Input: 
    - Directional request from the Brain
    - The route we are currently following 
    - How far from the center of the lane we are 
- Output:
    - If necessary, create a new route
    - If not, the existing route


MOVEMENT ACCELERATION:

- Input
    - Update on follow or not
        - If follow:
            - (If we received new data) Update on follow car, ( our simulated version of one)
- Output
    - One of:
        - The acceleration of a no-follow case
        - The acceleration of a follow case

ACCELERATION FILTER:

- Input: 
    - Acceleration from Movement acceleration
- Output :
    - Filtered based on:
        - High speed. Slow acceleration if we are approaching target speed,
        - Stopping. We want to stop when our follow has stopped. And once we get to such a slow speed, we just stop anyway 


Every frame:

- Acceleration 
    - Go to movement acceleration script (and filter). This will give us L (distance traveled this frame)
- Direction
    - Go to movement direction script, move by L.
