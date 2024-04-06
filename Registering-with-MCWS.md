# Things to know before registering  
First things first, MCWS was designed to work with arrays of global (planetwide) data. This means then, that **any plugin registering data with MCWS must be capable of providing global data.** 

MCWS expects arrays to arrive as a 3D jagged array with indices corresponding to the following axes:  
`array[longitude][latitude][altitude]`

The array for wind data must come as a `Vector3[][][]` array, with the `x`, `y`, and `z` components corresponding to the north/south, up/down, and east/west components, respectively, of the wind vector in meters per second. A positive value for each component corresponds to the following directions:
- `x`: south-to-north
- `y`: up
- `z`: west-to-east 

The arrays for temperature and pressure data must come as `double[][][]` arrays, with units of Kelvin and kPa, respectively.

In addition, all incoming arrays must follow a given set of rules:
- The dimensions for all three axes must be at least 2.
- The dimensions for the longitude and latitude axes must be even numbers (i.e. divisible by 2). The dimension for the altitude axis can be anything. 

For a given array of dimensions `M`x`N`x`H`, where `M`, `N`, and `H` correspond to longitude, latitude, and altitude, respectively, MCWS will assume the following: (assuming all dimensions are zero-indexed)
- The midpoint of the longitude axis (the midpoint between indices `M/2 - 1` and `M/2`) corresponds to the prime meridian, with data from points in the range `[0, M/2 - 1]` inclusive corresponding to the western hemisphere, while data from points in the range `[M/2, M - 1]` inclusive correspond to the eastern hemisphere. 
- The midpoint of the latitude axis (the midpoint between indices `N/2 - 1` and `N/2`) corresponds to the equator, with data from points in the range `[0, N/2 - 1]` inclusive corresponding to the northern hemisphere, while data from points in the range `[N/2, N - 1]` inclusive correspond to the southern hemisphere. 
- On the altitude axis, index `0` corresponds to sea level, while index `H-1` corresponds to the Karman Line.
MCWS has no way to verify that these assumptions are correct, so make sure your data is formatted correctly!

Under the hood, MCWS requests global data from two timesteps, then interpolates between them to derive point data. This means that it will not continually request global data; rather, it does so periodically at fixed intervals (determined by game time, not real time). This was done to limit the overhead of fetching new data. 

While this method greatly reduces how often data needs to be retrieved, it does pose a few problems. The most obvious is that the timestep for MCWS's data retrieval won't necessarily match that of the registered mod's data, forcing potentially costly interpolations. This would also possibly result in a loss of accuracy if local maximums and minimums in the mod's data get skipped over.  
To address both of these problems, when registering with MCWS, you can input