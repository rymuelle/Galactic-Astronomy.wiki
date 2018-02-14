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

The Sun and Jupiter are visualized as yellow and magenta dots where applicable. Orbits are drawn in translucent red points to better visualize motion and density of orbits. Horseshoe orbits are only visualized with ~1 orbit for clarity. 

IC one: ![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_one_120.png)

Three has interesting oscillating patterns worth better showing:


IC two: ![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_two_zoomed.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_two_full.png)
 
IC three:![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_three.png)


IC four:![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_four_200.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_four_400.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_four_1000.png)


IC five:![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_five.png)




//t3: 125.15
