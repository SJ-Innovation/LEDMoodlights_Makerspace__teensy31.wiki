# Features

## [Effect Function API](Effect-Function-API)

Allows the end user to connect their various effect functions to the call loop at specific frequencies, durations and in a settable order, without having to know whats going on behind the scenes. 

***


## [Colour/Pixel API](Colour-Pixel-API)

Allows all functions to accept a range of colour types including 24-bit ints and RGB/HSL/HSV Addressable pixels, transparently at a high level. Also allows for simple conversion between the various types. 
***


## [Sound API](Sound-API)

Accepts sound input using TeensyAudio library and performs various filters to allow effect functions direct access to key audio characteristics such as volume, dominant frequencies,  beat, etc. This allows effect functions to generate effects relating to audio. 
***


## [Low Level LED API](Low-Level-LED-API)

Allows for direct interfacing with the LEDs, allowing for effect functions to both read and write from the LEDs at any point. More complex effect functions can be created than the ones included in the Builtins library.

***


## [Built In Effects](Built-In-Effects)

Has basic functionality for commonly used tasks such as blanking, drawing rainbows effects and producing debug information that may be useful when debugging custom effects. 
***
