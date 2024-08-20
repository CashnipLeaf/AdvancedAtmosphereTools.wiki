This section covers config options that do not involve maps. These are best suited to body-wide changes.

# MolarMassCurve and AdiabaticIndexCurve

There are two FloatCurves that AdvAtmoTools can use: 
- MolarMassCurve, which defines the avg. molar mass as a function of altitude
- AdiabaticIndexCurve, which defines the adiabatic index as a function of altitude

Both of these floatcurves are placed inside the `AdvancedAtmosphereTools` top-level node, and function very similarly to the PressureCurve of a body, which defines static pressure as a function of altitude. 

IMPORTANT: 
- A given body can only have one MolarMassCurve and one AdiabaticIndexCurve.
- The units for molar mass are kg/mol, not g/mol. 
- Adiabatic index is one I don't expect people to use very much. Look it up if you want to know more.

As an example, here is how one might add a `MolarMassCurve` to Kerbin:
```
AdvancedAtmosphereTools
{
    body = Kerbin
    
    MolarMassCurve
    {
        key = 0 0.029 0 0
        key = 30000 0.029 0 -4E-6
        key = 31500 0.023 -4E-6 0
        key = 70000 0.023 0 0
    }
}
```

# Non-breathable Oxygenated Atmospheres  

Normally in KSP, if an atmosphere has oxygen, it is also assumed to be breathable. However, in real life, this may not necessarily be the case. There are many reasons why an atmosphere containing oxygen might not be breathable, such as too much oxygen, too little oxygen, or the presence of some other compound in the air that's poisonous. However, Jet engines may still work in such an atmosphere, even if Kerbals cannot breathe in it.

Advanced Atmosphere Tools adds a config option for instances like these. It goes under the same `AdvancedAtmosphereTools` that all the other config options go under. As an example, let's give Laythe a toxic atmosphere under the pretense of it having some mystery toxin in the atmosphere:
```
AdvancedAtmosphereTools
{
    body = Laythe

    atmosphereIsToxic = true
    atmosphereIsToxicMessage = There is some mysterious toxin in the atmosphere.
}
```
Additionally, the message that appears when the Kerbal is shown to be unable to take off their helmet can be customized to the user's liking.

# Max Temperature Angle Offset  

This functionality was adapted from the now-deprecated Sigma Heat Shifter mod, though with a completely different under-the-hood implementation.

Quoted from OhioBob:
> The way KSP computes temperatures, normally the hottest time of day would be when the hour angle is 0° (noon) and the coldest time of day would be when the hour angle is 180° (midnight). Of course this isn't how it is in real life because the air continues to heat up well past noon until the sun is finally low enough in the sky that things starts to cool off. To account for this, KSP shifts everything 45° so that the hottest time of day is halfway between noon and sunset, and the coldest time of day is halfway between midnight and sunrise. The problem is that this 45° shift is hardcoded.  This makes it impossible to correctly do atmospheres for things like tidally locked planets. Heat Shifter adds a parameter to the Atmosphere node called maxTempAngleOffset that allows us to set the offset to whatever number we want.

An example of how this would be configured for Adv. Atmo. Tools:
```
AdvancedAtmosphereTools
{
    body = Laythe

    maxTempAngleOffset = 0 
    //this will place the point of the highest temperature at the substellar point. This is appropriate for slow-rotating tidally locked bodies
}
```

# True Anomaly Float Curves

Advanced Atmosphere Tools adds two float curves to alter atmospheric pressure and molar mass based on True Anomaly. This may be useful for bodies with eccentric orbits where some compound freezes out of the atmosphere as the body gets farther from its star, then that same compound sublimates as the body nears periapsis.

The first floatcurve, `TrueAnomalyMolarMassOffsetCurve`, adds an offset to the body's molar mass. 

The second, `TrueAnomalyPressureMultiplierCurve`, adds a multiplier to overall pressure.
```
AdvancedAtmosphereTools
{
    body = Eeloo
    //Yes, I know Eeloo doesn't have an atmosphere. Just pretend it does for the sake of the example, m'kay?

    TrueAnomalyMolarMassOffsetCurve
    {
        key = 0 0 0 0
        key = 45 0 0 0
        key = 60 -0.01 0 0
        key = 300 -0.01 0 0
        key = 315 0 0 0
        key = 360 0 0 0
    }

    TrueAnomalyPressureMultiplierCurve
    {
        key = 0 1 0 0
        key = 45 1 0 0
        key = 60 0.8 0 0
        key = 300 0.8 0 0
        key = 315 1 0 0
        key = 360 1 0 0
    }
}
```