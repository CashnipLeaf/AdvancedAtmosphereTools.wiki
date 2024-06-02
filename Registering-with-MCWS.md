If you would like to supply data to MCWS with your own plugin, the API allows you to do this. There are three functions which you can call to register your mod:
```cs
RegisterWindData(string body, WindDelegate dlg, string name)
RegisterTemperatureData(string body, PropertyDelegate dlg, string name)
RegisterPressureData(string body, PropertyDelegate dlg, string name)
```
where
```cs
WindDelegate = Func<string, double, double, double, double, Vector3>;
PropertyDelegate = Func<string, double, double, double, double, double>;
```

Wind Vectors are done in the format of:
- X = North/South
- Y = Up/Down
- Z = East/West
where all values are in meters per second (m/s).

Temperature must be in Kelvin (K)
Pressure must be in Pascals (Pa)

## Plugin Registration: An Example   
Below is an example of how one might register their mod with MCWS via its API using the `System.Reflection` library:
```cs
using System;
using System.Reflection;
using UnityEngine;

//Replace the namespace with the namespace of your mod.
namespace MCWS_Example_Plugin
{
    using WindDelegate = Func<string, double, double, double, double, Vector3>;
    using PropertyDelegate = Func<string, double, double, double, double, double>; 

    [KSPAddon(KSPAddon.Startup.SpaceCentre, true)]
    public class MCWS_Register : MonoBehaviour
    {
        const string modname = "Example Plugin"; //Replace with the name of your mod.
        const string body = "Kerbin"; //Replace with the internal name of the body you want to register data for.

        //-------------DATA FUNCTIONS----------------
        Vector3 GetWind(string body, double lon, double lat, double alt, double time)
        {
            //insert function guts here
        }

        double GetTemperature(string body, double lon, double lat, double alt, double time)
        {
            //insert function guts here
        }

        double GetPressure(string body, double lon, double lat, double alt, double time)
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
                        wind.Invoke(null, new object[] { body, windfuncX, windfuncY, windfuncZ, modname, scaleFactor, interval });
                    }
                    if (temperature != null)
                    {
                        PropertyDelegate tempfunc = GetTemperature;
                        wind.Invoke(null, new object[] { body, tempfunc, modname, scaleFactor, interval });
                    }
                    if (pressure != null)
                    {
                        PropertyDelegate pressfunc = GetPressure;
                        wind.Invoke(null, new object[] { body, pressfunc, modname, scaleFactor, interval });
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