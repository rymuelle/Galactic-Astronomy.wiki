# Method:

Python based Runge-Kutta (4th order) numerical simulation of the three body problem. I originally tried an Euler method, but this clearly is not sufficient.

Functions used to find derivative:
https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L47

Advancing coordinates:
https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L90

Initial conditions:
https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L187

# Results table:

| Initial Condition | Stable/Horseshoe | Period (in units of problem)|
|:--|:--|:--
|1|yes|~120
|2|no|n/a
|3|yes|~125
|4|no|n/a
|5|yes|~125

Note: I am assuming that a relatively closed orbit is considered stable. In which case every horseshoe orbit is stable over 1000 time units. 

# Plots:



//t3: 125.15
