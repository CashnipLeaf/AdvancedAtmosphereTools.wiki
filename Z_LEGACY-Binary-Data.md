**IMPORTANT: This is a legacy feature. It will not receive any further updates beyond bug fixes and compatibility updates.** 

 
# The Binary Reader
If you have climate data stored in a binary format (e.g. `.bin`, `npy`, etc), then AdvAtmoTools can translate that binary data into usable in-game data.

There are a few things to know about the reader. First off, all data must be stored in row-major order in the following order:  
- `[data type, timestep, altitude, latitude, longitude]`  

Second, all data in your .bin files must be represented as floating points (`System.Single()` or `System.Double()` in C#) and stored in a little-endian byte order. If you have your data stored in a double-precision format, you will need to specify this in your config. 
- (IMPORTANT: If you incorrectly specify double-precision when your data is single-precision, or vice versa, this will lead to undefined behavior)

Thirdly, the default position for index 0 on the longitude axis is 0 degrees longitude, or the prime meridian. (This position can be adjusted, details are further below)

Lastly, the data must have the following units:
- Wind: m/s, with the X component representing north/south, Y component representing up/down, and Z component representing east/west.
- Temperature: Kelvin (K)
- Pressure: Pascals (Pa)

**Failure to meet the above criteria will result in undefined behavior.**

## The Configs  
The binary file reader also uses .cfg files to determine how to read the data. This starts with the same top-level node as the flowmaps, `MCWS_DATA`, with the `body` key indicating the celestial body the data is meant for. (Again, this is the **internal** name of the body)  

NOTE: No examples are shown here, but Flowmaps and binary data can go in the same `MCWS_DATA` node. 

(All examples going forward will use Kerbin as an example, but this will work for **any** other celestial body)
```
MCWS_DATA
{
    body = Kerbin
}
```

From there, there are two main ways to configure the reader to read your .bin file, depending on how the data is ordered.

### Single Data File   
If your data was outputted as a single .bin file, then this is the option you want to choose. Add a node to the top-level node called `Combined_Data`, like so:
```
MCWS_DATA
{
    body = Kerbin

    Combined_Data
    {

    }
}
```
There are seven total keys you need to add to the `Combined_Data` node, plus a bunch of optional key. The required keys are as follows:
```
path = //filepath to file inside the GameData folder
readOrder = windY, windZ, windX, temperature, spacer, pressure //sets the order to read the data. 

sizeLon = //integer for the size of the longitude axis
sizeLat = //integer for the size of the latitude axis
sizeAlt = //integer for the size of the altitude axis
timesteps = //integer for the number of timestamps
timestepLength = //duration between timestamps in seconds
```
The optional keys are as follows:
```
scaleFactor = /float, sets the spacing between altitude layers. If not entered, a default value of 1 will be used. This value cannot be less than 1.
initialOffset = //integer, the number of bytes to skip over at the beginning of the file. If not entered, a default value of 0 will be used.
modelTop = //float, The altitude in meters where the data set ends. Above this altitude, MCWS will begin to switch over to using stock values. If set to 0, this key will be ignored. Default value is 0.
invertAltitude = //boolean. By default, MCWS will read altitude layers as though they are arranged from bottom to top. Set this to true to reverse the reading order for altitude layers.
longitudeOffset = //float, Rotate your data set around the planet on the longitudinal axis. This can help center properties for tidally locked bodies.
verticalWindMultiplier = //float, Multiply vertical winds by this value.
timeOffset = //float, your data set will start this many seconds into its loop.

doublePrecision = //boolean, set this to "true" if your data is encoded as double-precision floats rather than single-precision
```
- For the `readOrder` key, you can change the order of the values shown to match the order that your data is stored in. If there is a set of data in the .bin file that MCWS won't use between sets of data that MCWS will use, you can add a "spacer" value to skip over that section of data.   
NOTE: You may not have duplicates of any values in the readorder except for the "spacer" value.
- The `scaleFactor` key sets spacing between layers on an exponential basis. A value of 1 means layers are spaced evenly apart. A value greater than 1 results in layers spaced closer together near sea level and farther apart at higher altitudes. As an example, a value of 1.2 means that the spacing between layers increases by a factor of 1.2 for each subsequent layer.

Your final `MCWS_DATA` node might look something like the following:
```
MCWS_DATA
{
    body = Kerbin

    Combined_Data
    {
        path = MyClimateData/data.bin
        readOrder = windY, windZ, windX, temperature, pressure

        sizeLon = 64
        sizeLat = 32
        sizeAlt = 10
        timesteps = 10
        timestepLength = 3600
        scaleFactor = 1.2
        initialOffset = 128
        modelTop = 28000
        invertAltitude = true
    }
}
```

### Multiple Data Files   
If you have multiple .bin files, MCWS provides the option to interpret them individually. You can any or all of the following three nodes to your `MCWS_DATA` node:
```
MCWS_DATA
{
    body = Kerbin

    Wind_Data
    {

    }

    Temperature_Data
    {

    }

    Pressure_Data
    {

    }
}
```

All three nodes must have the following set of required values:
```
sizeLon = //integer for the size of the longitude axis
sizeLat = //integer for the size of the latitude axis
sizeAlt = //integer for the size of the altitude axis
timesteps = //integer for the number of timestamps
timestepLength = //duration between timestamps in seconds
```
Plus the following set of optional values:
```
scaleFactor = /float, sets the spacing between altitude layers. If not entered, a default value of 1 will be used. This value cannot be less than 1.
initialOffset = //integer, the number of bytes to skip over at the beginning of the file. If not entered, a default value of 0 will be used.
modelTop = //float, The altitude in meters where the data set ends. Above this altitude, MCWS will begin to switch over to using stock values. If set to 0, this key will be ignored. Default value is 0.
invertAltitude = //boolean. By default, MCWS will read altitude layers as though they are arranged from bottom to top. Set this to true to reverse the reading order for altitude layers.
longitudeOffset = //float, Rotate your data set around the planet on the longitudinal axis. This can help center properties for tidally locked bodies.
verticalWindMultiplier = //float, Multiply vertical winds by this value.
timeOffset = //float, your data set will start this many seconds into its loop.

doublePrecision = //boolean, set this to "true" if your data is encoded as double-precision floats rather than single-precision
```

The `Temperature_Data` and `Pressure_Data` nodes only need one filepath input, like so:
```
path = //filepath to file inside the GameData folder
```
The `Wind_Data` node is a bit more complicated, due to having three separate components. Wind data can be inputted as a single file for all three components, or as a separate file for each of the components. 

In the case of a separate file for each wind component, you will instead add the following three keys to your `Wind_Data` node:
```
path_X = //path to wind in X (north/south) axis
path_Y = //path to wind in Y (vertical) axis
path_Z = //path to wind in Z (east/west) axis
```

In the case of a single file for all three components, you will want to add the following key/value pairs to your `Wind_Data` node:  
```
combined = true
path = //path to file
readOrder = windX, windY, windZ //the order that the wind data components are arranged in. you may change the order of these values as needed, but all three must be present.
``` 
You may optionally add the following key:
```
verticalWindMultiplier = //(optional, float) Multiply vertical winds by this value.
```
Your final `MCWS_DATA` node might look something like the following:
```
MCWS_DATA
{
    body = Kerbin

    Wind_Data //only the "single file for wind data" case is shown
    {
        combined = true
        path = MyClimateData/winddata.bin
        readOrder = windY, windZ, windX

        sizeLon = 64
        sizeLat = 32
        sizeAlt = 10
        timesteps = 10
        timestepLength = 3600
        initialOffset = 128
        scaleFactor = 1.2
        modelTop = 28000
        invertAltitude = true
    }

    Temperature_Data
    {
        path = MyClimateData/temperaturedata.bin

        sizeLon = 64
        sizeLat = 32
        sizeAlt = 10
        timesteps = 10
        timestepLength = 3600
        initialOffset = 128
        scaleFactor = 1.2
        modelTop = 28000
        invertAltitude = true
    }

    Pressure_Data
    {
        path = MyClimateData/pressuredata.bin

        sizeLon = 64
        sizeLat = 32
        sizeAlt = 10
        timesteps = 10
        timestepLength = 3600
        initialOffset = 128
        scaleFactor = 1.2
        modelTop = 28000
        invertAltitude = true
    }
}
```