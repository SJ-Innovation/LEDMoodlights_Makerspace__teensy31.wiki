# **Effect Function API**

### Important Notes
Effects are not called in the main loop at maximum frequency unless specifically ordered to do so. 

Effect should be written as functions in the CustomEffects.cpp file. They should NOT be prototyped in CustomEffects.h, instead they should be prototyped just above the RegisterCustomEffects function so as to keep the file readable. 

External files may be included in CustomEffects.cpp as long as the effect function is accessible from the RegisterCustomEffects function.


***

## Registering New Effects

New effects are registered in the **RegisterCustomEffects** function (CustomEffects.cpp) which is called once, and only once at initialisation. This function must **_NEVER_** be called by any effect functions. 

Effect functions can be registered by any of the following methods:


1.  `RegisterEffectFunctionTo(u_int8_t Index, float Frequency, float DisplayTime, void (*EffectFunction)(void));`
 
* This registers an effect function to the given Index in the effect order table.

2.  `RegisterNextEffect(float Frequency, float DisplayTime, void (*EffectFunction)(void));`

* This registers an effect to the next available space in the effect table. If in doubt. Use this one. 

**Index** -> This _must_ be in the range of 0->MAX_EFFECT_FUNCTIONS. Effects registered with a lower index will occour earlier than those with a higher index. Each time the effect changes the currently selected index increases by 1. 

**Frequency** -> This represents how many times per second an effect function is set to fire at. Can be any +ve non zero representing the call rate in Hz.

**DisplayTime** -> How long the effect is to run for, in Seconds, before changing to the next effect in the effect table. 

**EffectFunction** -> Pointer to the effect function to register. Sounds complicated. Really isnt, literally just the name of the effect function you defined. See Examples for ideas. Effect functions must have no arguments and return void. 


***

## Effect Calling

Effects are called in the order set by their position in the effect registration table. This is set when the functions are registered at initialisation. 

They are called for the duration, and at the frequency set by their registration parameters. It is more than possible to write the same effect function to the register multiple times with different parameters. This is fine. 

Before the effect function is called, PreCall (CustomEffects.cpp) is called. This happens regardless of the effect function being called next.

After the effect function returns, and before returning to the main loop, PostCall (CustomEffects.cpp) is called, this happens regardless of the effect called prior or next. 