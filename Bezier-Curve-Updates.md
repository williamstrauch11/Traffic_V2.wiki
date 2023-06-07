Find a way to quantify how jarring the curve is. 
Idea 1: Use a curvature function along the curve in our bezier trial gameobject. Than play around with parameters to see how they effect this curvature (assuming we determine curvature to be a good assessment of jerk)

Then, we should be able to develop a general case for how jarring a curve will be, knowing that it is the standard output of our curve_calcs, and knowing all we know about the control points (the two vectors)
