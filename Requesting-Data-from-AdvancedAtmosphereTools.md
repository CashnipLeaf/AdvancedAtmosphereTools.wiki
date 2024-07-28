Advanced Atmosphere Tools allows other mods to request data through its API, which is a static class called `AAT_API`. Both Global and Point data can be requested. You can request the instantaneous data being used by the mod's Flight Scene Handler (known internally as the FlightHandler), or you can request it from whatever body and timestamp you choose. In the latter case, AdvAtmoTools will request global data from whichever mod has the data, and depending on if global or point data was requested, it will either pass the entire array or interpolate point data from it. 

NOTE: all functions have their return value listed in front of the actual function name.

## Requesting FlightHandler Data  
There are four functions provided to retrieve the point data that the FlightHandler is using at that moment, based on the position of the active vessel:
- `Vector3 GetCurrentWindVec()`: Returns the current wind vector in the global coordinate frame.[1]
- `Vector3 GetRawWindVec()`: Returns the current wind vector in the local coordinate frame.[2]
- `double GetCurrentTemperature()`: Returns the current temperature in Kelvin (K).
- `double GetCurrentPressure()`: Returns the current pressure in Pascals (Pa).  

All four functions will throw an `InvalidOperationException()` if you attempt to call them outside of the `Flight` scene, as the FlightHandler is not active outside of this scene.

## Requesting Global Data
You may call one of three functions to request global data from any body at any timestamp:
- `float[][,,] GetGlobalWindData(string body, double time)`
- `float[,,] GetGlobalTemperatureData(string body, double time)`
- `float[,,] GetGlobalPressureData(string body, double time)`   

Where:
- `body` is the Internal name of the body you want to request data for.
- `time` is the Timestamp.

AdvAtmoTools will then retrieve the array of global data from the plugin that has registered for that body, or return `null` if either the body does not exist in-game or if no plugin has registered for that body. 

All three functions will throw one of the following exceptions if the corresponding condition is met:
- `ArgumentNullException()`: The `body` argument was null or returned an empty string.
- `ArgumentOutOfRangeException()`: The `time` argument was non-finite or was less than zero.  

If the data retrieval process itself throws an exception, AdvAtmoTools will return `null` and log the exception.

## Requesting Point Data
You may call one of three functions to request point data from any body at any timestamp:
- `Vector3 GetWindData(string body, double lon, double lat, double alt, double time)`
- `double GetTemperatureData(string body, double lon, double lat, double alt, double time)`
- `double GetPressureData(string body, double lon, double lat, double alt, double time)`   

Where:
- `body` is the Internal name of the body you want to request data for.
- `lon` is the Longitude.
- `lat` is the Latitude.
- `alt` is the Altitude.
- `time` is the Timestamp.

AdvAtmoTools will then try to retrieve the array of global data from the plugin that has registered for that body, then derive point data from that array. If the returned array of global data is null, AdvAtmoTools will return a zero vector in the case of wind, or the stock parameter from the given body based on altitude in the case of temperature and pressure.

All three functions will throw one of the following exceptions if the corresponding condition is met:
- `ArgumentNullException()`: The `body` argument was null or returned an empty string.
- `ArgumentOutOfRangeException()`: Any of the four `double` arguments were non-finite, the `time` argument was less than zero, the `lon` argument was greater than 180 or less than -180, or the `lat` argument was greater than 90 or less than -90.

If the data retrieval process itself throws an exception, MCWS will return the aforementioned stock parameter and log the exception.

# Requesting Data: An Example
You can call all of the above-listed functions directly by adding AdvAtmoTools as a project reference, then add the following to whatever file will access the API:
```cs
using AdvancedAtmosphereTools;
```
You can then call the functions directly like so:
```cs
AAT_API.GetCurrentWindVec();
```
However, if that is not possible or practical for whatever reason, you can also use the `System.Reflection` library to access the API. Below is an example of how to do that, with this specific example fetching the wind vector, temperature, and pressure being used by the `FlightHandler`:
```cs
using System;
using System.Reflection;
using UnityEngine;

//Replace the namespace with the namespace of your mod.
namespace AAT_Example_Plugin
{
    [KSPAddon(KSPAddon.Startup.Flight, false)]
    public class AAT_Register : MonoBehaviour
    {
        //the info about the methods
        MethodInfo wind;
        MethodInfo temperature;
        MethodInfo pressure;

        void Start()
        {
            try
            {
                Type MCWS = null;
                foreach (var assembly in AssemblyLoader.loadedAssemblies)
                {
                    if (assembly.name == "AdvancedAtmosphereTools")
                    {
                        var types = assembly.assembly.GetExportedTypes();
                        foreach (var type in types)
                        {
                            if (type.FullName == "AdvancedAtmosphereTools.AAT_API")
                            {
                                AAT = type;
                            }
                        }
                    }
                }
                if (AAT != null)
                {
                    //Get the method info
                    wind = AAT.GetMethod("GetCurrentWindVec");
                    temperature = AAT.GetMethod("GetCurrentTemperature");
                    pressure = AAT.GetMethod("GetCurrentPressure");

                    return;
                }
            }
            catch (Exception e)
            {
                Debug.LogError("Exception thrown when retrieving AdvancedAtmosphereTools API information: " + e.ToString());
            }
        }

        void FixedUpdate()
        {
            Vector3 windvec = Vector3.zero;
            if (wind != null)
            {
                windvec = wind.Invoke(null, new object[]{});
            }

            double temp = 0.0;
            if (temperature != null)
            {
                temp = temperature.Invoke(null, new object[]{});
            }

            double press = 0.0;
            if (pressure != null)
            {
                press = pressure.Invoke(null, new object[]{});
            }

            //do stuff with these values
        }
    }
}
```