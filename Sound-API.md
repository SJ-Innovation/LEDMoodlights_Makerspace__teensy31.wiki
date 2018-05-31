The sound API has been built to make it as simple as possible to write effects that are dependant on characteristics of an input sound wave. Whether this be from a sound system, MP3 player etc. 

## Sound Functions

From CustomEffects.cpp, the sound API is available from **SoundAnalyser** which uses the various Analysers below to carry out the Built In functions also listed. 

### Raw Analysers

* **FFTAnalyser** -> Produces a 1024 point Fourier Transform of the input sound wave. Internally this has the relative powers of all 1024 frequencies.

* **PeakAnalyser** -> Produces an output that represents the overall peak volume of the sound input

* **RMSAnalyser** -> Produces an output that represents the time dependant volume of the sound input



### Derived Analysers & Outputs

* **BeatDetector**
* **DominantFrequency