The additive synthesizer should have the following features, applied mostly in the order below:

1. Start with N partials of equal amplitude & phase.
2. Create M voices and detune / phase shift each partial differently.
3. Apply a volume envelope as a function of time & partial index.
4. Apply stereo pan.
5. Apply a volume envelope as a function of time & **frequency**.
6. Apply delay.

Step 1 is pretty straightforward. The number of partials should be *fixed* (e.g. 256). They can be filtered by frequency in a later step.

Step 2 requires these parameters:
* Number of voices (could be a fixed upper-limit if that makes things simpler)  
* Detune spread  
* Phase spread  

Detune and phase spread could be applied in a number of ways, which will be experimented with. 1: each PARTIAL is detuned by `rand(detuneSpread)` and phase shifted similarly. 2: each VOICE is detuned & shifted as a whole. Or 3: some combination of the above.  
Whole-voice detune has many applications, like in supersaws, so I think that's at least something that should be attempted.

The goal of step 3 is to create a function A(t, idx) to describe the amplitude of the partial at index idx and time t.
Step 3 requires the following:
* A **bar graph** where X represents the partial index and Y represents the amplitude of that partial. There is one bar for each partial and the user can draw them individually.
* Variation: Seed + Amount knobs. These apply a random offset to each partial, as denoted by the Amount and the Seed. One could create some interesting effects by automating the seed parameter (which should smoothly transition between different seeds).
* ADSR + time-stretch by partial index knobs. The time-stretch allows for higher frequencies to have shorted attacks and releases, etc.

The goal of step 4 is to create a function alpha(t, idx) to describe the spatial position of the partial at index idx and time t.
Step 4 requires the following:
* The exact same structure as the volume enveloping, but the Y axis now represents the level of pan. The stereo pan can share the same ADSR + time-stretch envelope as the volume envelope for more efficient rendering.

The goal of step 5 is to create a function A(t, w) to describe the amplitude of the partial with frequency w at time t. We treat this separately than step 3 ( A(t, idx) ) in order to easily create filter sweeps, etc.
Step 5 requires:
* A **line graph** where X represents frequency and Y represents amplitude. The user can essentially manipulate a set of points that are connected linearly (and potentially add more points, up to a fixed limit?)
* ADSR+Depth+LFO Mix knob to control the mixing level of the filter.
* ADSR+Depth+LFO Shift knob that shifts the entire plot left/right.


Step 6 requires:
* Some way to control the time between each successive delay.
* Some way to control the amplitude of each successive delay.
* Some way to control the spatial location of each successive delay.

Delay is a bit tricky - view the wiki page for more info

Using the approach in the time domain where we buffer into the future, the parameters would be:
* Spacing knob to indicate time between each echo.
* Decay rate that indicates the amplitude lost *per echo*
* ADSR+Depth+LFO pan knob that indicates the amount to pan each echo, relative to the previous one.