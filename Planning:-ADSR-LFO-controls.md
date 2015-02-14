When controlling volume over time, or filter shift over time, etc, ADSR envelopes and LFOs can be used.

In the context of volume enveloping, ADSR and LFOs can be applied to individual frequencies, such that the volume of one frequency is described differently than for another frequency. This also applies to panning (and panning within the delay effect).

In the context of a frequency filter, the controls merely describe the *shift* (any maybe stretch) of the filter envelope. It's not very intuitive to have the filter be shifted differently for each frequency. Then the filter shape actually loses meaning.

We need to determine the appropriate control scheme for each of these scenarios.

Partial Volume Envelope
--------
A decent control scheme is `env(idx, t) = ADSR(idx, t) * (1+LfoDepth*sin(LfoPhase(idx, t)).

ADSR(t) is already pretty well-defined: basic ADSR envelope with duration stretched by a factor influenced by `idx`.

`LfoPhase(idx, t)` is currently just some constant multiplied by t, such that all partials have the same LFO frequency. For volume / panning, it would be beneficial to have something like the ADSR `stretch` parameter also for LFO. This could be linked to the ADSR stretch knob for UI simplicity, though that doesn't have any performance benefits. It would actually be very useful to have the frequency be controlled by an ADSR envelope.

`LfoDepth` could also be more usable if it were controlled via an ADSR. However, it need not start and end at a level of 0. If we define a 3-point envelope, that may give sufficient control: startLevel, attackTime, sustainLevel, releaseLevel, releaseTime (plus a stretch parameter). The envelope becomes a linear interpolation from start to sustain, and then sustain to release when the note is released. This also solves the issue of needing another knob for the total depth.

This could be compatible with the other ADSR by modifying the other implementation to support a release level, and then setting A=0, multiplying *everything* by startLevel, D=attackTime, S=sustainLevel/startLevel, R=releaseTime, and then releaseLevel=releaseLevel/startLevel.

Frequency Filter
--------
The simplest control scheme is `offset(t) = ADSR(t) + LfoDepth*sin(LfoPhase(t))`

Just like with the volume envelope, it would be more useful if LfoDepth were controlled via an ADSR-like envelope. The one described above should work fine, just without the frequency-specific stretch parameters.

Implementation
--------
Having ADSR controls for both LFO depth & frequency in the volume envelope means at least 10 parameters, so it should probably be considered as a different "stage" than the ADSR volume envelope. On the other hand, LfoDepth can be configured to initially just display a constant until clicked to expand, as could the LFO frequency. Then the interface becomes manageable.

For the frequency-based filtering, it only really makes sense if ADSR and LFO are all displayed together. Therefore, for consistency, it seems better to organize them the same way for the volume enveloping.