MCWS allows other mods to request data through its API, which is a static class called `MCWS_API`. Both Global and Point data can be requested. You can request the instantaneous data being used by the mod's Flight Scene Handler (known internally as the `FlightHandler`), or you can request it from whatever body and timestamp you choose. In the latter case, MCWS will request global data from whichever mod has the data, and depending on if global or point data was requested, it will either pass the entire array or interpolate point data from it. 

NOTE: all functions have their return value listed in front of the actual function name.

## Requesting FlightHandler Data  
There are seven functions provided to request the data being used by the `FlightHandler`. The first four shown below will retrieve the point data that the `FlightHandler` is using at that moment, based on the position of the active vessel:
- `Vector3 GetCurrentWindVec()`: Returns the current wind vector in the global coordinate frame.[1]
- `Vector3 GetRawWindVec()`: Returns the current wind vector in the local coordinate frame.[2]
- `double GetCurrentTemperature()`: Returns the current temperature.
- `double GetCurrentPressure()`: Returns the current pressure.   

The next three functions shown below will return one of the two data arrays that the `FlightHandler` has cached for each data type. MCWS will select which of the two arrays to return on a nearest-neighbor basis based on the current in-game time.
- `Vector3[][][] GetCurrentWindData()`: Returns a wind data array.
- `double[][][] GetCurrentTemperatureData()`: Returns a temperature data array.
- `double[][][] GetCurrentPressureData()`: Returns a pressure data array.

All seven functions will throw an `InvalidOperationException()` if you attempt to call them outside of the `Flight` scene, as the FlightHandler is not active outside of this scene.

[1] coordinate frame the game uses for all physics calculations   
[2] coordinate frame normal to the surface

## Requesting Global Data
You may call one of three functions to request global data from any body at any timestamp:
- `Vector3[][][] GetGlobalWindData(string body, double time)`
- `double[][][] GetGlobalTemperatureData(string body, double time)`
- `double[][][] GetGlobalPressureData(string body, double time)`   

Where:
- `body` is the Internal name of the body you want to request data for.
- `time` is the Timestamp.

MCWS will then retrieve the array of global data from the plugin that has registered for that body, or return `null` if either the body does not exist in-game or if no plugin has registered for that body. 

All three functions will throw one of the following exceptions if the corresponding condition is met:
- `ArgumentNullException()`: The `body` argument was null or returned an empty string.
- `ArgumentOutOfRangeException()`: The `time` argument was non-finite or was less than zero.  

If the data retrieval process itself throws an exception, MCWS will return `null` and log the exception.

## Requesting Point Data
You may call one of three functions to request point data from any body at any timestamp:
- `Vector3 GetGlobalWindData(string body, double lon, double lat, double alt, double time)`
- `double GetGlobalTemperatureData(string body, double lon, double lat, double alt, double time)`
- `double GetGlobalPressureData(string body, double lon, double lat, double alt, double time)`   

Where:
- `body` is the Internal name of the body you want to request data for.
- `lon` is the Longitude.
- `lat` is the Latitude.
- `alt` is the Altitude.
- `time` is the Timestamp.

MCWS will then try to retrieve the array of global data from the plugin that has registered for that body, then derive point data from that array. If the returned array of global data is null, MCWS will return a zero vector in the case of wind, or the stock parameter from the given body based on altitude in the case of temperature and pressure.

All three functions will throw one of the following exceptions if the corresponding condition is met:
- `ArgumentNullException()`: The `body` argument was null or returned an empty string.
- `ArgumentOutOfRangeException()`: Any of the four `double` arguments were non-finite, the `time` argument was less than zero, the `lon` argument was greater than 180 or less than -180, or the `lat` argument was greater than 90 or less than -90.

If the data retrieval process itself throws an exception, MCWS will return the aforementioned stock parameter and log the exception.

# Requesting Data: An Example
You can call all of the above-listed functions directly by adding MCWS as a project reference, then add the following to whatever file will access the API:
```cs
using ModularClimateWeatherSystems;
```
However, if that is not practical, you can also use the `System.Reflection` library to access the API. Below is an example of how to do that, with this specific example fetching the wind vector, temperature, and pressure being used by the `FlightHandler`:
```cs
using System;
using System.Reflection;
using UnityEngine;

//Replace the namespace with the namespace of your mod.
namespace MCWS_Example_Plugin
{
    [KSPAddon(KSPAddon.Startup.Flight, false)]
    public class MCWS_Register : MonoBehaviour
    {
        MethodInfo wind;
        MethodInfo temperature;
        MethodInfo pressure;
        

        //-----------------------REGISTRATION--------------------------------

        void Start()
        {
            CheckMCWS();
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

        bool CheckMCWS()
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
                    //Get the method info
                    wind = MCWS.GetMethod("GetCurrentWindVec");
                    temperature = MCWS.GetMethod("GetCurrentTemperature");
                    pressure = MCWS.GetMethod("GetCurrentPressure");

                    return true;
                }
                return false;
            }
            catch (Exception e)
            {
                Debug.LogError("Exception thrown when retrieving MCWS API information: " + e.ToString());
            }
            return false;
        }
    }
}
```