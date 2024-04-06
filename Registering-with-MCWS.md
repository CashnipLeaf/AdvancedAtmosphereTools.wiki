# Things to know before registering  
First things first, MCWS was designed to work with arrays of global (planetwide) data. This means then, that **any plugin registering data with MCWS must be capable of providing global data.** 

## Data Format  
MCWS expects arrays to arrive as a 3D jagged array with dimensions corresponding to the following axes:  
`array[longitude][latitude][altitude]`

All incoming arrays must follow a given set of rules:
- The dimensions for all three axes must be greater than or equal to 2.
- The dimensions for the longitude and latitude axes must be even numbers (i.e. divisible by 2). The dimension for the altitude axis does not have this requirement. 

There are no hard rules on maximum array size. However, I caution against using arrays larger than 180x90x10 to limit memory usage.

The array for wind data must come as a `Vector3[][][]` array, with the `x`, `y`, and `z` components of the Vector3 structs corresponding to the north/south, up/down, and east/west components, respectively, of the wind vector in meters per second. A positive value for each component corresponds to the following directions:
- `x`: south-to-north
- `y`: up
- `z`: west-to-east 

MCWS will transform the vector to the global coordinate frame before using it.

The arrays for temperature and pressure data must come as `double[][][]` arrays, with units of Kelvin and kPa, respectively.

For a given array of dimensions `M`x`N`x`H`, where `M`, `N`, and `H` correspond to longitude, latitude, and altitude, respectively, MCWS will assume the following: (assuming all dimensions are zero-indexed)
- The midpoint of the longitude axis (the midpoint between indices `M/2 - 1` and `M/2`) corresponds to the prime meridian, with data from points in the range `[0, M/2 - 1]` inclusive corresponding to the western hemisphere, while data from points in the range `[M/2, M - 1]` inclusive correspond to the eastern hemisphere. 
- The midpoint of the latitude axis (the midpoint between indices `N/2 - 1` and `N/2`) corresponds to the equator, with data from points in the range `[0, N/2 - 1]` inclusive corresponding to the northern hemisphere, while data from points in the range `[N/2, N - 1]` inclusive correspond to the southern hemisphere. 
- On the altitude axis, index `0` corresponds to sea level, while index `H-1` corresponds to the Karman Line.  

Aside from the array size rules, MCWS has no way to verify that these assumptions are correct, so make sure your data is formatted correctly!

## Other Considerations
Under the hood, MCWS requests global data from two timesteps, then interpolates between them to derive point data. This means that it will not continually request global data; rather, it does so periodically at fixed intervals (determined by game time, not real time). This was done to limit the overhead of fetching new data. 

While this method greatly reduces how often data needs to be retrieved, it does pose a few problems. The most obvious is that the timestep for MCWS's data retrieval won't necessarily match that of the registered mod's data, forcing potentially costly interpolations. This could also lead to reduced accuracy if local maximums and minimums in the mod's data get skipped over.  
To address both of these problems, when data registering with MCWS, you can input a time step value, which MCWS will use to set the timestamps where it fetches new data. This means that, assuming the time stamps are synchronized, you can pass an array as-is without needing to interpolate between two entire arrays.  

**IMPORTANT:** MCWS will assume the first timestamp in your data set is 0.0 seconds, KSP universal time. If this is not the case, it may **completely** negate the benefit of a synchronized time step.

# Registering with MCWS  
MCWS provides six functions to register data, two for each of wind, temperature, and pressure. You may call these functions during any scene other than the `Flight` scene. I recommend registering during either the `MainMenu` or `SpaceCentre` scene.
```cs
RegisterWindData(string body, GlobalWindDelegate dlg, string name)
RegisterTimestepWindData(string body, GlobalWindDelegate dlg, string name, double timestep)

RegisterTemperatureData(string body, GlobalPropertyDelegate dlg, string name)
RegisterTimestepTemperatureData(string body, GlobalPropertyDelegate dlg, string name, double timestep)

RegisterPressureData(string body, GlobalPropertyDelegate dlg, string name)
RegisterTimestepPressureData(string body, GlobalPropertyDelegate dlg, string name, double timestep)
```
For all functions: 
- The `body` argument corresponds to the *internal* name of the body you want to register data for.
- The `GlobalWindDelegate` or `GlobalPropertyDelegate` argument corresponds to the function that MCWS will call to retrieve data.
- The `name` argument corresponds to a name for your mod. (This is only used for logging and debugging purposes, but you cannot leave it empty)
The `Timestep` variant of each function includes the aforementioned timestep input in the form of the `timestep` argument, which corresponds to the timestep in seconds. If you use the regular variety of each function, MCWS will use a default timestep of 300 seconds (5 minutes).

Your `GlobalWindDelegate` function must be convertible to a `Func<string, double, Vector3[][][]>`   
Your `GlobalPropertyDelegate` functions must be convertible to a `Func<string, double, double[][][]>`   
Where:
- `string` corresponds to the body that data will be retrieved from
- `double` corresponds to the timestamp in KSP universal time (seconds since the start of a save).
- `Vector3[][][]` or `double[][][]` (the return values) correspond to the data array.   

All six functions have a boolean return value. They will return `true` if registration was successful, return `false` if another mod has already registered for that body, or throw one of the following exceptions if the corresponding condition is met:
- `InvalidOperationException()`: You attempted to register during the `Flight` scene.
- `ArgumentNullException()`: The `dlg` argument was null, or either the `body` or `name` argument was null or was an empty string.
- `ArgumentOutOfRangeException()`: The `timestep` argument was non-finite or was less than or equal to 0.
- `RankException()`: The returned data array did not have the correct number of dimensions (3).
- `FormatException()`: The returned data array did not meet the aforementioned array size rules.

## Plugin Registration   
Below is an example of how one might register their mod with MCWS via its API using the `System.Reflection` library:
```cs
using System;
using System.Reflection;
using UnityEngine;

//Replace the namespace with the namespace of your mod.
namespace MCWS_Test_Plugin
{
    //DO NOT TOUCH THESE
    using GlobalWindDelegate = Func<string, double, Vector3[][][]>; //body, time, global wind data (return value)
    using GlobalPropertyDelegate = Func<string, double, double[][][]>; //body, time, global temperature or pressure data (return value)

    [KSPAddon(KSPAddon.Startup.SpaceCentre, true)]
    public class MCWS_Register : MonoBehaviour
    {
        private const string modname = "My Plugin"; //Replace this with the name of your mod.
        private const string body = "Kerbin"; //Replace this with the internal name of the body you want to register data for.
        private const double interval = 300.0; //Replace this with the timestep of your data set

        //-------------DATA FUNCTIONS----------------
        Vector3[][][] GetWind(string body, double time)
        {
            //your function to retrieve global wind data
        }

        double[][][] GetTemperature(string body, double time)
        {
            //your function to retrieve global temperature data
        }

        double[][][] GetPressure(string body, double time)
        {
            //your function to retrieve global pressure data
        }

        //-----------------------REGISTRATION--------------------------------

        void Start()
        {
            RegisterMCWS();
            Destroy(this);
        }

        bool RegisterMCWS()
        {
            try
            {
                Type MCWS = null;
                foreach(var assembly in AssemblyLoader.loadedAssemblies)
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
                        GlobalWindDelegate windfunc = GetWind;
                        wind.Invoke(null, new object[] { body, windfunc, modname, interval });
                    }
                    if (temperature != null)
                    {
                        GlobalPropertyDelegate tempfunc = GetTemperature;
                        wind.Invoke(null, new object[] { body, tempfunc, modname, interval });
                    }
                    if (pressure != null)
                    {
                        GlobalPropertyDelegate pressfunc = GetPressure;
                        wind.Invoke(null, new object[] { body, pressfunc, modname, interval });
                    }
                    return true;
                }
                return false;
            }
            catch (Exception e)
            {
                Debug.LogError("[" + modname + "] An exception occurred when registering with MCWS. Exception thrown: " + e.ToString());
            }
            return false;
        }
    }
}
```