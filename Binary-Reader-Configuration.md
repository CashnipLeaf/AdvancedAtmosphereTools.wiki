MCWS includes a plugin to read .bin (binary) files containing climate/weather data. This page will show you how to use it.

## Before You Use The Reader   
There are a few things to know about the reader plugin. First off, all data must be stored in row-major order in the following order:  
- `[data type, timestep, altitude, latitude, longitude]`  

Second, all data in your .bin files must be represented as the `float` data type (32-bit floating point, or `System.Single()` in C#) and stored in a little-endian byte order.

Lastly, the data must have the following units:
- Wind: m/s, with the X component representing north/south, Y component representing up/down, and Z component representing east/west.
- Temperature: Kelvin (K)
- Pressure: Pascals (Pa)

**Failure to meet the above criteria will result in undefined behavior in either the reader plugin or the main MCWS plugin.**

## The Configs  
The reader plugin uses .cfg files to determine how to read the data. This starts with a top-level node called `MCWS_DATA`, with a `body` key indicating the celestial body the data is meant for.

(All examples going forward will use Kerbin as an example, but this will work for any other celestial body)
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
There are eight total keys you need to add to the `Combined_Data` node, plus two optionals key. They are as follows:
```
path = //filepath to file inside the GameData folder
readOrder = windY, windZ, windX, temperature, spacer, pressure //sets the order to read the data. 

sizeLon = //integer for the size of the longitude axis
sizeLat = //integer for the size of the latitude axis
sizeAlt = //integer for the size of the altitude axis
timesteps = //integer for the number of timestamps
timestepLength = //duration between timestamps in seconds
scaleFactor = //(optional, float) sets the spacing between altitude layers. If not entered, a default value of 1 will be used. This value cannot be less than 1.
initialOffset = //(optional, int) the number of bytes to skip over at the beginning of the file. If not entered, a default value of 0 will be used.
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

All three nodes must have the following set of values:
```
sizeLon = //integer for the size of the longitude axis
sizeLat = //integer for the size of the latitude axis
sizeAlt = //integer for the size of the altitude axis
timesteps = //integer for the number of timestamps
timestepLength = //duration between timestamps in seconds
scaleFactor = //(optional) sets the spacing between altitude layers. If not entered, a default value of 1 will be used. This value cannot be less than 1
initialOffset = //(optional, int) the number of bytes to skip over at the beginning of the file. If not entered, a default value of 0 will be used.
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
        scaleFactor = 1.2
        initialOffset = 128
    }

    Temperature_Data
    {
        path = MyClimateData/temperaturedata.bin

        sizeLon = 64
        sizeLat = 32
        sizeAlt = 10
        timesteps = 10
        timestepLength = 3600
        scaleFactor = 1.2
    }

    Pressure_Data
    {
        path = MyClimateData/pressuredata.bin

        sizeLon = 64
        sizeLat = 32
        sizeAlt = 10
        timesteps = 10
        timestepLength = 3600
        scaleFactor = 1.2
    }
}
```