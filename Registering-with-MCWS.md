# Things to know before registering  
First things first, Modular Climate & Weather Systems was designed to work with arrays of global (planetwide) data. This means that any plugin registering data with MCWS **must be capable of providing global data.**

Under the hood, MCWS requests global data from two timesteps, then interpolates between them to derive point data. This means that it will not continually request global data; rather, it does so periodically at fixed intervals (determined by game time, not real time). This was done to limit the overhead of fetching new data. 

While this method greatly reduces how often data needs to be retrieved, it does pose a few problems. The most obvious is that the timestep for MCWS's data retrieval won't necessarily match that of the registered mod's data, forcing potentially costly interpolations. This could also lead to reduced accuracy if local maximums and minimums in the mod's data get skipped over.  

To address both of these problems, when registering with MCWS, you can input a time step value, which MCWS will use to set the timestamps where it fetches new data. This means that, assuming the time stamps are synchronized, you can pass an entire array as-is without needing to interpolate between two arrays, which can be very time-consuming, especially if your dataset is of a fairly high resolution.  

**IMPORTANT:** MCWS will assume the first timestamp in your data set is 0.0 seconds, KSP universal time. If this is not the case, it may **completely** negate the benefit of a synchronized time step. 

## Data Formatting  
MCWS expects arrays to arrive as a 3D multidimensional array with dimensions corresponding to the following axes:  
`array[altitude, latitude, longitude]`

All incoming arrays must follow a given set of rules:
- The dimensions for all three axes must be greater than or equal to 2.
- The dimensions for the longitude and latitude axes must be even numbers (i.e. divisible by 2). The dimension for the altitude axis does not have this requirement. 

There are no hard rules on maximum array size. However, I caution against using arrays larger than 10x90x180 to limit memory usage.

Wind data must come as three separate `float[,,]` arrays, one for each of the `x`, `y`, and `z` components of the wind, which correspond to the north/south, up/down, and east/west directions, respectively, of the wind vector in meters per second. A positive value for each component corresponds to the following directions:
- `x`: south-to-north
- `y`: up
- `z`: west-to-east 

MCWS will transform the vector to the global coordinate frame before using it.

The arrays for temperature and pressure data must come as `float[,,]` arrays, with units of Kelvin and kPa, respectively.

For a given array of dimensions `M`x`N`x`H`, where `M`, `N`, and `H` correspond to altitude, latitude, and longitude, respectively, MCWS will assume the following: (assuming all dimensions are zero-indexed)
- The midpoint of the longitude axis (the midpoint between indices `H/2 - 1` and `H/2`) corresponds to the prime meridian, with data from points in the range `[0, H/2 - 1]` inclusive corresponding to the western hemisphere, while data from points in the range `[H/2, H - 1]` inclusive correspond to the eastern hemisphere. 
- The midpoint of the latitude axis (the midpoint between indices `N/2 - 1` and `N/2`) corresponds to the equator, with data from points in the range `[0, N/2 - 1]` inclusive corresponding to the northern hemisphere, while data from points in the range `[N/2, N - 1]` inclusive correspond to the southern hemisphere. 
- On the altitude axis, index `0` corresponds to sea level, while index `M-1` corresponds to the Karman Line.  

Aside from the array size rules, MCWS has no way to verify that these assumptions are correct, so make sure your data is formatted correctly!

# Registering with MCWS  
MCWS's API consists of a static class called `MCWS_API`, which provides all of the functions needed to register with it.

MCWS provides six functions to register data, two for each of wind, temperature, and pressure. You may call these functions during any scene other than the Flight scene. I recommend registering during either the MainMenu or SpaceCentre scene.
```cs
RegisterWindData(string body, PropertyDelegate dlgx, PropertyDelegate dlgy, PropertyDelegate dlgz, string name, bool scaleLog)
RegisterTimestepWindData(string body, PropertyDelegate dlgx, PropertyDelegate dlgy, PropertyDelegate dlgz, string name, bool scaleLog, double timestep)

RegisterTemperatureData(string body, PropertyDelegate dlg, string name, bool scaleLog)
RegisterTimestepTemperatureData(string body, PropertyDelegate dlg, string name, bool scaleLog, double timestep)

RegisterPressureData(string body, PropertyDelegate dlg, string name, bool scaleLog)
RegisterTimestepPressureData(string body, PropertyDelegate dlg, string name, bool scaleLog, double timestep)
```
For all functions: 
- The `body` argument corresponds to the *internal* name of the body you want to register data for.
- The `dlg` argument(s) corresponds to the function that MCWS will call to retrieve data.
- For wind data, the `dlgX`, `dlgY`, and `dlgZ` arguments correspond to the functions that MCWS will call to retrieve the X, Y, and Z components of the wind, respectively.
- The `name` argument corresponds to a name for your mod. (This is only used for logging and debugging purposes, but you cannot leave it empty)
- The `scaleLog` argument determines if the spacing between altitude layers should be interpreted as logarithmically spaced (`true`) or evenly spaced (`false`). Logarithmic spacing results in layers being spaced closer together near sea level and farther apart near the Karman line.
- The `Timestep` variant of each function includes the aforementioned timestep input in the form of the `timestep` argument, which corresponds to the timestep in seconds. If you use the regular version of each function, MCWS will use a default timestep of 300 seconds (5 minutes).
  
Your `PropertyDelegate` functions must be convertible to a `Func<string, double, float[,,]>`   
Where:
- `string` corresponds to the body that data will be retrieved from
- `double` corresponds to the timestamp in KSP universal time (seconds since the start of a save).
- `float[,,]` (the return values) correspond to the data array.   

All six functions have a boolean return value. They will return `true` if registration was successful, return `false` if another mod has already registered for that body, or throw one of the following exceptions if the corresponding condition is met:
- `InvalidOperationException()`: You attempted to register during the `Flight` scene.
- `ArgumentNullException()`: Any of the `dlg` arguments was null, or either the `body` or `name` argument was null or was an empty string.
- `ArgumentOutOfRangeException()`: The `timestep` argument was non-finite or was less than or equal to 0.

MCWS will sample some data from the inputted delegate function(s) to check that things are working properly and data is formatted correctly before completing the registration process. It will throw one of following exceptions if the corresponding condition is met:
- `ArgumentNullException()`: At least one of the returned data arrays was null.
- `FormatException()`: The returned data array did not meet the aforementioned array size rules. The `RegisterWindData` functions can also throw this exception if the three returned wind arrays are not of identical dimensions.  

If no exceptions are thrown, and no other mod has registered data for the given body, then your mod will be registered as a data source for MCWS.

## Plugin Registration: An Example   
Below is an example of how one might register their mod with MCWS via its API using the `System.Reflection` library:
```cs
using System;
using System.Reflection;
using UnityEngine;

//Replace the namespace with the namespace of your mod.
namespace MCWS_Example_Plugin
{
    using GlobalPropertyDelegate = Func<string, double, float[,,]>; 

    [KSPAddon(KSPAddon.Startup.SpaceCentre, true)]
    public class MCWS_Register : MonoBehaviour
    {
        const string modname = "Example Plugin"; //Replace with the name of your mod.
        const string body = "Kerbin"; //Replace with the internal name of the body you want to register data for.
        const double interval = 300.0; //Replace with the timestep of your data set

        //-------------DATA FUNCTIONS----------------
        float[,,] GetWindX(string body, double time)
        {
            //insert function guts here
        }
        float[,,] GetWindY(string body, double time)
        {
            //insert function guts here
        }
        float[,,] GetWindZ(string body, double time)
        {
            //insert function guts here
        }

        float[,,] GetTemperature(string body, double time)
        {
            //insert function guts here
        }

        float[,,] GetPressure(string body, double time)
        {
            //insert function guts here
        }

        //-----------------------REGISTRATION--------------------------------

        void Start()
        {
            try
            {
                Type MCWS = null;
                foreach (var assembly in AssemblyLoader.loadedAssemblies)
                {
                    if (assembly.name == "ModularClimateWeatherSystems")
                    {
                        var types = assembly.assembly.GetExportedTypes();
                        foreach (var type in types)
                        {
                            if (type.FullName == "ModularClimateWeatherSystems.MCWS_API")
                            {
                                MCWS = type;
                            }
                        }
                    }
                }
                if (MCWS != null)
                {
                    MethodInfo wind = MCWS.GetMethod("RegisterTimestepWindData");
                    MethodInfo temperature = MCWS.GetMethod("RegisterTimestepTemperatureData");
                    MethodInfo pressure = MCWS.GetMethod("RegisterTimestepPressureData");

                    if (wind != null)
                    {
                        PropertyDelegate windfuncX = GetWindX;
                        PropertyDelegate windfuncY = GetWindY;
                        PropertyDelegate windfuncZ = GetWindZ;
                        wind.Invoke(null, new object[] { body, windfuncX, windfuncY, windfuncZ, modname, false, interval });
                    }
                    if (temperature != null)
                    {
                        PropertyDelegate tempfunc = GetTemperature;
                        wind.Invoke(null, new object[] { body, tempfunc, modname, false, interval });
                    }
                    if (pressure != null)
                    {
                        PropertyDelegate pressfunc = GetPressure;
                        wind.Invoke(null, new object[] { body, pressfunc, modname, false, interval });
                    }
                    return;
                }
            }
            catch (Exception e)
            {
                Debug.LogError("Exception thrown when registering with MCWS: " + e.ToString());
            }
        }
    }
}
```