If you would like to supply data to AdvancedAtmoTools with your own plugin, the API allows you to do this. There are three functions which you can call to register your mod:
```cs
RegisterWindData(string body, WindDelegate dlg, string name)
RegisterTemperatureData(string body, PropertyDelegate dlg, string name)
RegisterPressureData(string body, PropertyDelegate dlg, string name)
```
where
```cs
WindDelegate = Func<string, double, double, double, double, Vector3>; //body, lon, lat, alt, time, Vector3 (return value)
PropertyDelegate = Func<string, double, double, double, double, double>; //body, lon, lat, alt, time, double (return value)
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
namespace AAT_Example_Plugin
{
    using WindDelegate = Func<string, double, double, double, double, Vector3>;
    using PropertyDelegate = Func<string, double, double, double, double, double>; 

    [KSPAddon(KSPAddon.Startup.SpaceCentre, true)]
    public class AAT_Register : MonoBehaviour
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
                Type AAT = null;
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
                    MethodInfo wind = AAT.GetMethod("RegisterWindData");
                    MethodInfo temperature = AAT.GetMethod("RegisterTemperatureData");
                    MethodInfo pressure = AAT.GetMethod("RegisterPressureData");

                    if (wind != null)
                    {
                        WindDelegate windfunc = GetWind;
                        wind.Invoke(null, new object[] { body, windfunc, modname });
                    }
                    if (temperature != null)
                    {
                        PropertyDelegate tempfunc = GetTemperature;
                        temperature.Invoke(null, new object[] { body, tempfunc, modname });
                    }
                    if (pressure != null)
                    {
                        PropertyDelegate pressfunc = GetPressure;
                        pressure.Invoke(null, new object[] { body, pressfunc, modname });
                    }
                    return;
                }
            }
            catch (Exception e)
            {
                Debug.LogError("Exception thrown when registering with AdvancedAtmosphereTools: " + e.ToString());
            }
        }
    }
}
```