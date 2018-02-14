# Method:

Python based Runge-Kutta (4th order) numerical simulation of the three body problem. I originally tried an Euler method, but this clearly is not sufficient.

I also added some energy calculations for fun to see the effect of Jupiter on orbital energy. I am fairly confident it works, but I could have made a mistake. 

Functions used to find derivative:
https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L37

Advancing coordinates:
https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L154

Initial conditions:
https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L282

Energy: https://github.com/rymuelle/Galactic-Astronomy/blob/master/three_body_motion.py#L62


# Results table:

| Initial Condition | Stable/Horseshoe | Period (in units of problem)|
|:--|:--|:--
|1|yes (with oscillations)|~120/2*pi
|2|no|n/a
|3|yes (with oscillations)|~125/2*pi
|4|no|n/a
|5|yes|~125/2*pi

Note: I am assuming that a relatively closed orbit is considered stable. In which case every horseshoe orbit is stable over 1000 time units. 

# Plots:

The Sun and Jupiter are visualized as yellow and magenta dots where applicable. Orbits are drawn in translucent red points to better visualize motion and density of orbits. Horseshoe orbits are only visualized with ~1 orbit for clarity. 

IC one: ![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_one_120.png)

One has interesting oscillating patterns worth better showing:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_one_zoomed_tip_2000.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_one_zoomed_x_axis_2000.png)


IC two: ![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_two_zoomed.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_two_full.png)
 
IC three:![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_three.png)


IC four:![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_four_200.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_four_400.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_four_1000.png)


Detailed orbit around Jupiter:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_4_jupiter_zoom_400.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_4_jupiter_zoom_bigger_400.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_4_jupiter_zoom_bigger_1000.png)

IC five:![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_five.png)


It's also interesting to see IC5 + IC4 overlayed:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/xy_position_4%2B5.png)

# Energy:

I was wondering if we could see the energy change on IC4 by Jupiter, so I plotted energy vs distance to Jupiter vs energy, d(energy)/dt, and velocity:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/energy_juptier_4_1000.png)

What we see here is constant energy orbits, with changes of orbital energy when approaching Jupiter (0 on the y axis). This is more clearly shown by the derivative:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/dEnergy_juptier_4_log.png)

The velocity plot just looks cool. The cone centered around one shows the orbits predominantly around the sun. The dark spot at zero shows orbits around Jupiter:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/velocity_juptier_4_1000.png)


IC2 is originally bound, but gets kicked from the solar system. The last line here shows it has positive energy:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/energy_juptier_2.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/energy_juptier_2_log.png)

The other orbits don't get near Jupiter, and thus don't change energy much:

![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/dEnergy_juptier_5.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/energy_juptier_5.png)
![](https://github.com/rymuelle/Galactic-Astronomy/blob/master/output/velocity_juptier_5.png)



//t3: 125.15
