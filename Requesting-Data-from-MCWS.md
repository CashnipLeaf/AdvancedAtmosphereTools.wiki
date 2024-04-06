# General Information  
MCWS allows other mods to request data through its API. Both Global and Point data can be requested. You can request the instantaneous data being used by the mod's Flight Scene Handler (known internally as the `FlightHandler`), or you can request it from whatever body and timestamp you desire. In the latter case, MCWS will request global data from whichever mod has the data. 

## FlightHandler Data  
There are seven functions provided to request the data being used by the FlightHandler:
- `Vector3 GetCurrentWindVec()`: 
- `Vector3 GetRawWindVec()`:
- `double GetCurrentTemperature()`:
- `double GetCurrentPressure()`:
- `Vector3[][][] GetCurrentWindData()`:
- `double[][][] GetCurrentTemperatureData()`:
- `double[][][] GetCurrentPressureData()`: