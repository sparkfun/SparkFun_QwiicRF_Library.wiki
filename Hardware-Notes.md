## Antenna

Line-of-sight testing in ideal conditions has produced reliable links at up to 1.5 miles (2.5 km) using the integrated inverted-F type antenna. If you would like to use an external antenna, a u.fl connector is supplied on the board. In order to use an external antenna, you will need to remove the 0-Ohm link connecting the antenna feed to the integrated antenna and close the jumper to the u.fl connector. This jumper is actually an unpopulated 0603 footprint and can be used for matching components where necessary. An additional 0603 footprint straddles the antenna feed and can be used to shunt it to ground using a capacitor in order to mitigate coupling effects. 

The integrated antenna can be removed entirely if you don't need it which will decrease the area of the board by roughly half. First you must desolder the 0-Ohm links used as mechanical reinforcement, then you can snap the antenna off along the v-score. 

To avoid signal attenuation, mounting hardware used in the standoff holes closest to the antenna should be non-metallic.

## Mounting

The mounting holes in the Qwiic RF Board are spaced at standard Qwiic system spacing in the short dimension in order to be compatible with the mounting holes on the [Qwiic Shield for Arduino](https://www.sparkfun.com/products/14352). In the long direction, the mounting holes are staggered in order to be compatible with the mounting holes on R3 style Arduino compatible development boards such as the [SparkFun BlackBoard](https://www.sparkfun.com/products/14669).