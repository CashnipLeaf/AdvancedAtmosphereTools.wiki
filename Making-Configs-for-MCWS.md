MCWS has two systems for adding data to planets:
1. A system that bases its data on textures (or "maps", if you will)
2. A system that directly uses binary data

This page will show you how to use these systems.

# Textures/Maps
MCWS can use data encoded as a texture/map. There are four options for doing so:
- Flowmap, which encodes wind data as a texture
- TemperatureOffsetMap, which adds a straight offset to the temperature in the area
- TemperatureSwingMultiplierMap, which adds a multiplier to the day/night temperature swing in the area
- PressureMultiplierMap, which adds a multiplier to the static pressure

A given body can have multiple of these maps, allowing for more varied pressure/temperature behavior with altitude

# Flowmaps  
Flowmaps encode wind data into a texture file, with red representing east/west, green representing north/south, and blue representing up/down. If desired, multiple of them can be used to define prevailing winds at different altitudes. 

An important thing to note is that a flowmap reads a value on a range of [-1,1], while the color on a flowmap has a range of [0,1]. Thus, a color of `0.5`, or 127 on the color range [0,255] represents a neutral (or zero) wind speed for that direction. 
- On the Red (R) channel, a positive value represents a west-to-east wind flow, while negative represents east-to-west.
- On the Green (G) channel, a positive value represents a south-to-north wind flow, while a negative value represents north-to-south.
- On the Blue (B) channel, a positive value represents an upwards wind flow, while a negative value represents a downwards wind flow.

**IMPORTANT:** The flowmap should **not** be flipped on the horizontal or vertical axis.

## Basic Flowmap Usage  
To add a flowmap, we first start with a Top-Level config node called `MCWS_DATA`. Then we add a `body` key to represent the body we want to add the flowmap to. 
NOTE: This is the **internal** name of the body, not the display name.  

Then, we create a `Flowmap` node.
```
MCWS_DATA
{
    body = Kerbin

    Flowmap
    {

    }
}
```
Next, we can add the following five keys to the flowmap node:
```
windSpeed = (base wind speed in m/s)
minAlt = (minimum altitude this flowmap will apply to, in meters. default is zero, or sea level)
maxAlt = (maximum altitude this flowmap will apply to, in meters. default is infinity)
useThirdChannel = (true/false. if set to true, CPWE will read the flowmap's blue channel. default is false)
map = (file path to your texture, starting inside the GameData folder. e.g. "MyFlowMaps/Kerbin_flowmap.png")
    //I recommend using a flowmap that has a 2:1 aspect ratio (i.e. 1024x512 pixels)
```
NOTE: The windSpeed key defines the maximum wind speed for *each component.* Therefore, it is possible to have a local wind speed higher than the base speed depending on the values in the flowmap.

Your final `MCWS_Data` node might look something like this:
```
MCWS_DATA
{
    body = Kerbin

    Flowmap
    {
        windSpeed = 20
        maxAlt = 20000
        minAlt = 5000
        useThirdChannel = true
        map = MyFlowMaps/Kerbin_flowmap.png
    }
}
```
You may add multiple `Flowmap` nodes if desired.

## Advanced Flowmap Usage  
This section covers more advanced settings that can be used with flowmaps. All of these must be placed **inside** the corresponding flowmap node.

## Altitude-based Fade Behavior   
When using the minAlt and maxAlt keys, default fade behavior is set up so that the flowmap will fade in/out at the upper and lower 10% of the pattern or the upper and lower 1000m (1km), whichever is lower. However, that may not be ideal for some applications, and greater control over fade behavior may be desired.  

### AltitudeRange
Flowmaps can take in an `AltitudeRange {}` node which provides start and end points for fade behavior. 
```
AltitudeRange
{
    startStart = (The lowest altitude where the flowmap will take effect)
    startEnd = (The lowest altitude where the flowmap will be at 100% of its base speed)
    endStart = (The highest altitude where the flowmap will be at 100% of its base speed)
    endEnd = (The highest altitude where the flowmap will take effect)
}
```
Between startStart and startEnd, and endStart and endEnd, the flowmap's speed will be linearly interpolated between 0% and 100% of the base speed. This setting will be most useful if you plan to stack flowmaps on top of each other for different wind patterns at different altitude ranges.  
Note: If any keys are missing from an `AltitudeRange {}` node, the default values and fade behavior from the minAlt and maxAlt keys will be used instead.

### AltitudeSpeedMultiplierCurve  
If even greater control over altitude fading is desired, or if you want the wind speed to go over 100% of the base speed at any point, then you may elect to use an `AltitudeSpeedMultiplierCurve {}` floatcurve instead of the `AltitudeRange {}` node, which fits in as shown here:
```
AltitudeSpeedMultiplierCurve
{
    //Adds a multiplier to the wind speed based on altitude. 
    //This multiplier cannot go below zero (i.e. if a multiplier less than zero is outputted, it is instead set to zero).
}
```
If you want the wind speed to be fully faded out, the multiplier should return zero. It is up to you to ensure that your floatcurve does this properly.

## Additional Flowmap Settings   
Flowmaps can have different base speeds set on all three axes. In addition, each of the three axes can also take in an additional wind speed multiplier vs altitude curve, which gets added on top of the fade behavior settings mentioned above. Also, these multiplier curves are not clamped and can go negative if desired. 
```
//The following keys set the wind speed for each axis. 
//In the event that one or more of these keys are not entered, 
//    the value from the default windSpeed key will be used instead.

eastWestWindSpeed = (wind speed in m/s in the east/west direction, or red channel)
northSouthWindSpeed = (wind speed in m/s in the north/south direction, or green channel)
verticalWindSpeed = (wind speed in m/s in the up/down direction, or blue channel)

//Additional Wind Speed Multiplier vs Altitude curves for each axis
//If the given curve is not inputted, it is assumed to return 1 at all altitudes.
EastWestAltitudeSpeedMultiplierCurve
{ 
    //Adds an additional multiplier to the east/west (red) wind component based on altitude.
}
NorthSouthAltitudeSpeedMultiplierCurve
{ 
    //Adds an additional multiplier to the north/south (green) wind component based on altitude.
}
VerticalAltitudeSpeedMultiplierCurve
{ 
    //Adds an additional multiplier to the vertical (blue) wind component based on altitude.
}
```
These next few options allow you to make the flowmap's wind patterns more dynamic by having them change over time. Time is measured in seconds since the start of the save (Year 1, Day 1, 0h, 0m, 0s).
```
TimeSettings //controls fade-in and fade-out
{
    interval = //the total duration of the time interval
    duration = //the duration that the wind lasts within the time interval, starting at the beginning of the interval
    fadeIn = //the time it takes for the wind begins to fade in from 0 at the beginning of its duration
    fadeOut = //the time it takes for the wind to fade out to 0 at the end of its duration
    offset = //how much to offset the beginning of the interval by
}

TimeSpeedMultiplierCurve
{
    //Adds a multiplier to the wind speed based on the time.
    //This multiplier is applied to all three components of the wind speed
    //NOTE: this will override the TimeSettings node.
}
```
# TemperatureOffsetMap, TemperatureSwingMultiplierMap, and PressureMultiplierMap  

These three maps are grouped into one section because they have nearly identical functionality, and all have the same keys.

For this example, I will show how a `TemperatureOffsetMap` is set up, though all three of these maps are set up in the same way.

**IMPORTANT:** Similar to the flowmaps, these maps should **not** be flipped on the horizontal or vertical axis.

Using the same `MCWS_DATA` top-level node as the Flowmaps, we add a `TemperatureOffsetMap` node to the `MCWS_DATA` node:
```
MCWS_DATA
{
    body = Kerbin
    
    TemperatureOffsetMap
    {

    }
}
```
The following keys and floatcurves then can be entered:
```
map = //file path to the map, starting inside KSP's GameData folder
deformity = //the range between the minimum (totally black, hex color #000000) and maximum (fully white, hex color #FFFFFF) values of the map
offset = //the value that the minimum on the map corresponds to
normalizeAltitudeCurves = //boolean, set this to true if your altitude multiplier curve uses a 0-1 scale instead of a 0-(edge of atmosphere) scale

AltitudeMultiplierCurve
{
    //float curve specifying a multiplier for the effect based on altitude. 
    //Default has the effect terminating at 30% of the body's atmosphere height
}

TimeMultiplierCurve
{
    //float curve specifying a multiplier for the effect based on time.
}
```
If this looks somewhat similar to a heightmap's node, that is intentional. This is intended to be used by planet modders who are used to PQS mods.

For the `TemperatureOffsetMap`, the value derived from the map will get directly added to the temperature. As an example, if the value derived from the map is 30, then the temperature in the region will receive an increase of 30K (Kelvin).

For both the `TemperatureSwingMultiplierMap` and `PressureMultiplierMap`, the value derived from the map is added to 1. As an example, if the value derived from a `PressureMultiplierMap` is 0.1, this will correspond to a 1.1x multiplier (10% increase) to static pressure, while a derived value of -0.1 corresponds to a 0.9x multiplier (10% decrease) to static pressure.

## Map Scrolling

All four maps have the ability to scroll across the body in the east/west direction. You must first enter the following key into the map's node to specify that it can scroll:
```
canScroll = True
```
Then, you must add ONE of the following keys to specify the scrolling speed:
```
scrollPeriod = //the time it takes for the map to make one rotation around the body
scrollRate = //the rate that the map scrolls around the body in radians per second
scrollRateD = //the rate that the map scrolls around the body in degrees per second
```
A positive value will lead to the map scrolling east-to-west, while a negative value leads to scrolling west-to-east.

NOTE: if a scrolling rate/period that would lead to undefined behavior is entered, scrolling will be disabled for that map as a failsafe.

# The Binary Reader
If you have climate data stored in a binary format (e.g. `.bin`, `npy`, etc), then MCWS can translate that binary data into usable in-game data.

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