Advanced Atmosphere Tools primarily uses maps for its data. There are six maps and two floatcurves that AdvAtmoTools will accept:  

**FloatCurves:**
- MolarMassCurve, which defines the avg. molar mass as a function of altitude
- AdiabaticIndexCurve, which defines the adiabatic index as a function of altitude.

A given body can only have one MolarMassCurve and one AdiabaticIndexCurve.

**Maps:**
- Flowmap, which encodes wind data as a texture
- TemperatureOffsetMap, which adds a straight offset to the temperature in the area
- TemperatureSwingMultiplierMap, which adds a multiplier to the day/night temperature swing in the area
- PressureMultiplierMap, which adds a multiplier to the static pressure
- MolarMassOffsetMap, which adds an offset to the molar mass
- AdiabaticIndexOffsetMap, which adds an offset to the adiabatic index.

A given body can have multiple of these maps, allowing for more varied pressure/temperature behavior with altitude.

# Flowmaps  
Flowmaps encode wind data into a texture file, with red representing east/west, green representing north/south, and blue representing up/down. If desired, multiple of them can be used to define prevailing winds at different altitudes. 

An important thing to note is that a flowmap reads a value on a range of [-1,1], while the color on a flowmap has a range of [0,1]. Thus, a color of `0.5`, or 127 on the color range [0,255] represents a neutral (or zero) wind speed for that direction. 
- On the Red (R) channel, a positive value represents a west-to-east wind flow, while negative represents east-to-west.
- On the Green (G) channel, a positive value represents a south-to-north wind flow, while a negative value represents north-to-south.
- On the Blue (B) channel, a positive value represents an upwards wind flow, while a negative value represents a downwards wind flow.

**IMPORTANT:** The flowmap should **not** be flipped on the horizontal or vertical axis.

## Basic Flowmap Usage  
To add a flowmap, we first start with a Top-Level config node called `AdvancedAtmosphereTools`. Then we add a `body` key to represent the body we want to add the flowmap to. 
NOTE: This is the **internal** name of the body, not the display name.  

Then, we create a `Flowmap` node.
```
AdvancedAtmosphereTools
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

Your final `AdvancedAtmosphereTools` node might look something like this:
```
AdvancedAtmosphereTools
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

# FloatCurves

There are two FloatCurves that AdvAtmoTools can use: 
- MolarMassCurve, which defines the avg. molar mass as a function of altitude
- AdiabaticIndexCurve, which defines the adiabatic index as a function of altitude

Both of these floatcurves are placed inside the `AdvancedAtmosphereTools` top-level node, and function very similarly to the PressureCurve of a body, which defines static pressure as a function of altitude. 

IMPORTANT: 
- The units for molar mass are kg/mol, not g/mol. 
- Adiabatic index is one I don't expect people to use very much. Look it up if you want to know more.

As an example, here is how one might add a `MolarMassCurve` to Kerbin:

```
AdvancedAtmosphereTools
{
    body = Kerbin
    
    MolarMassCurve
    {
        //insert keys here
    }
}
```

# The Other Maps

TemperatureOffsetMap, TemperatureSwingMultiplierMap, PressureOffsetMap, MolarMassOffsetMap, and AdiabaticIndexOffsetMap are grouped into one section because they have nearly identical functionality, and all have the same keys.

For this example, I will show how a `TemperatureOffsetMap` is set up, though all of these maps are set up in the same way.

**IMPORTANT:** Similar to the flowmaps, these maps should **not** be flipped on the horizontal or vertical axis.

Using the same `AdvancedAtmosphereTools` top-level node as the Flowmaps, we add a `TemperatureOffsetMap` node to the `MCWS_DATA` node:
```
AdvancedAtmosphereTools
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