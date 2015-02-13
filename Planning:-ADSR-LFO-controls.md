When controlling volume over time, or filter shift over time, etc, ADSR envelopes and LFOs can be used.

In the context of volume enveloping, ADSR and LFOs can be applied to individual frequencies, such that the volume of one frequency is described differently than for another frequency.

In the context of a frequency filter, the controls merely describe the *shift* (any maybe stretch) of the filter envelope. It's not very intuitive to have the filter be shifted differently for each frequency. Then the filter shape actually loses meaning.

We need to determine the appropriate control scheme for each of these scenarios.

Frequency Filter
--------
The simplest control scheme is `offset(t) = ADSR(t) + LfoDepth*sin(LfoPhase(t))`

Partial Volume Envelope
--------
A decent control scheme is `env(idx, t) = ADSR(idx, t) * (1+LfoDepth*sin(LfoPhase(idx, t)).

ADSR(t) is already pretty well-defined: basic ADSR envelope with duration stretched by a factor influenced by `idx`.