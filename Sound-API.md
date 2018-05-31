The sound API has been built to make it as simple as possible to write effects that are dependant on characteristics of an input sound wave. Whether this be from a sound system, MP3 player etc. 

## **Sound Functions**

From CustomEffects.cpp, the sound API is available from **SoundAnalyser** which uses the various Analysers below to carry out the Built In functions also listed. 

## Raw Analysers & Useful Functions

* **FFTAnalyser** -> Produces a 1024 point Fourier Transform of the input sound wave. Internally this has the relative powers of all 1024 frequencies. **Note: Each Bin is 43Hz from the previous. Therefore Fbin = BinIndex * 43 -> See builtin FreqOf() Function.**
    * **.output[BinIndex]** -> Raw u_int16_t of each of the 512 (0-511) frequency bins of the FFT. See TeensyAudio Library for more info.
    * **.read(BinIndex)** -> Float (0-1) of each of the 512 frequency bins. 


* **PeakAnalyser** -> Produces an output that represents the overall peak volume of the sound input
    * .**read()** -> Float (0-1) representing the maximum peak detected. Affected by DC offset. 
    * **.readPeakToPeak()** -> Float (-1-1) representing the maximum peak delta detected. Not affected by DC offset. 
* **RMSAnalyser** -> Produces an output that represents the time dependant volume of the sound input
    * .**read()** -> Float (0-1) representing the maximum peak detected. Not affected by DC offset. 

***

## Derived Analysers & Outputs

* **BeatDetector** -> Produces an output whenever a beat was detected in the input sound

* **DominantFrequency** -> Uses the FFT Analyser to determine the frequency with the greatest received power

* **VolumeRMS** -> Uses RMS Analyser to determine the average volume of the input sound

* **VolumePeak** -> Uses Peak Analyser to determine the momentary peak volume of the input sound