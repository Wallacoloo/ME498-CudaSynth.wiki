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

Step 3 requires the following:
* A **bar graph** where X represents the partial index and Y represents the amplitude of that partial. There is one bar for each partial and the user can draw them individually.
* Variation: Seed + Amount knobs. These apply a random offset to each partial, as denoted by the Amount and the Seed. One could create some interesting effects by automating the seed parameter (which should smoothly transition between different seeds).
* ADSR + time-stretch by partial index knobs. The time-stretch allows for higher frequencies to have shorted attacks and releases, etc.

Step 4 requires the following:
* The exact same structure as the volume enveloping, but the Y axis now represents the level of pan. The stereo pan can share the same ADSR + time-stretch envelope as the volume envelope for more efficient rendering.

Step 5:

Step 6:
