Merging for Speed Gain: (MFC)

Order of Events

- Initiate
    - When we are being limited in our acceleration in our lane
    - If not in a cooldown
        - Ask for data in front windshield ( if not updated within a given timeframe)
        - Perform initial lane comparison (ILC) using Group A values
            - If both Left and Right fail, Cooldown (proportionally to the degree to which the ILC failed)
            - If both passed, move with the more promising first
            - If only one passed, move with that one.
- Full lane check (FLC), adding Group B parameters multiplied by MFC sensitivity
    - If passed
        - If both lanes passed ILC, compare new lane value with other lane ILC
            - If still higher, TM
            - If lower, FLC other lane, then compare and with higher, TM
        - If this is the only lane that passed ILC
            - TM
    - If failed, 
        - go to other lane if both passed ILC
    - If all failed
        - Cooldown (proportionally to the degree to which the FLC failed)


Parameters: { -1 < x < 1 } (more positive -> more likely to change lanes)

Group A:

- Acceleration change ( + / - )
    - How our acceleration would change in the target lane vs our lane
    - Positive is increase, negative is decrease
- Frustration Time ( + / - )
    - Inertial preference will set this value somewhere negative as a default, depending on aggressiveness
        -  ~( -0.5 < x < 0 )
    - How long we have been in a non - ideal accelerative state relative to the other lanes
    - Can be negative, if we have been moving faster than those other lanes, even if under our target speed.
    - This value only starts to get updated when merging for speed gain is initiated
    - When we have changed lanes, value will temporarily dip negative. 
    - If merging for speed is no longer initiated and cool-down value is over, frustration time slowly return to default
- Aggressivness ( + / - )
    - Need to see if we should include this as its own parameter
- L/R convention ( - ), right lane only
    - Inversely proportional to congestion and overall speed, which we will be constantly aware of
        - Basically, if the roads are basically empty and we are going fast, we want to pass on the left
- Merging for Necessity ( - / + )
    - If we are thinking of merging for a necessary reason, add or subtract this to the value

Group B:

- Merge difficulty ( - )
    - Look in the rearview mirror, and figure out how difficult it will be to merge. 
    - Included in the calculation:
        - Density of cars adjacent and behind
        - Speed difference of those cars relative to us ( disruption of trailing car )


Try Merge (TM)
- Based on driver, we can indicate merge at different times. 
- Monitor lane in windshield and mirror
    - Don’t loose too much information on current lane conditions
- Aggressiveness of merge (AoM) is determined by 
    - Agressivness
    - FLC value
    - Time waiting for merge * aggressivness 
- Whether to merge is determined by
    - AoM
    - Size of gap (time)
- When monitoring for merge, keep performing ILC/MLC for this lane to determine whether conditions are still favorable to merge. 
- When possible, do a last blindspot check
    - I failed, go back to monitoring
- Merge when possible, initiate cooldown proportional to aggressiveness of driver. 

Merging for Lane Comfort (MLC)

Order of Events

- Initiate
    - When we are not in the right most lane
    - If not in a cooldown
    - Ask for data in front windshield ( if not updated within a given timeframe)
        - Perform Lane Comfort Assessment to determine whether to merge right, using group C values
            - If failed, cooldown proportional to failure amount. 
            - If passed, FLC
- Full lane check (FLC), adding Group B parameters, with MLC sensitivity
    - If passed
        - If both lanes passed ILC, compare new lane value with other lane LCA
            - TM
    - If failed
        - Cooldown (proportionally to the degree to which the FLC failed)


Parameters: { -1 < x < 1 } (more positive -> more likely to change lanes)

Group C:

- Lane ( + )
    - The further left you are, the higher the value. 
    - Furthest left lane has an added added value
- Speed relative to speed limit ( + / - )
    - The slower you are relative to the speed limit, the more positive. Faster, negative.
- Politeness ( + / - )
    - The more polite, the more positive. 
- Cars in front ( + / - )
    - If you are being limited in your acceleration by cars in lane, negative
    - If the lane ahead is relatively empty, more positive
- Cars behind ( + )
    - If someone is right behind you, negative. Inversely proportional to politeness
- Speed relative to the right ( + / - )
    - Faster, negative
    - Slower, positive
- Speed relative to cars to the left ( + / - )
    - Faster, positive
    - Slower, negative
- Inertia ( - )
    - The longer we’ve been chilling in this lane, the more negative 


Merging for Necessity

Order of Events

- Initiate
    - When we are within range of a necessary movement
        - Range: different for each element, also based on a driver’s aggressiveness or something
    - If not in a cooldown
    - Ask for data in front windshield ( if not updated within a given timeframe)
        - Perform Necessary Merge Assessment to determine whether to merge, using Group D values:
            - If failed, cooldown proportional to failure amount. 
            - If passed, FLC
- Full lane check (FLC), adding Group B parameters, with MLC sensitivity
    - If passed
        - If both lanes passed ILC, compare new lane value with other lane LCA
            - TM
    - If failed
        - Cooldown (proportionally to the degree to which the FLC failed)


Parameters: { -1 < x < 1 } (more positive -> more likely to change lanes)

Group D:

- Lane ( + )
    - The further away you are from the target lane, the more positive
- Distance ( - / +  )
    - The further away you are from the deadline point
- Comfort ( - / + ) 
    - How comfortable a driver is being forced to perform quick lane changes

