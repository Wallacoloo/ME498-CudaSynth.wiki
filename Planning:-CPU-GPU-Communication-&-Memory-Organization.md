Read the Delay Effect and Parameter Smoothing pages for more background on the decisions stated on this page.

We offload computations onto the GPU in blocks (of 512~ish samples). On the GPU side we will need the following *persistent* memory:
* 4 MB sample buffer. It must be this large to accommodate a delay effect operating in the time domain. For cache locality, it's *probably* best to use interleaved channel data.

We will need to send the following information to the GPU for every block:
* Fundamental frequency of the note being played.
* 2x parameter banks: one that indicates the parameter states for the beginning of this block, and another for the end of the block. The memory for this can be persistent, and we can make future optimizations that allow for this data to only be sent on relevant blocks.
* 1x static parameter states: this is for parameters that cannot be automated, such as the hand-drawn partial bar-graph and the filter line-graph.
* Number of samples since beginning of note (i.e. index of first sample to be computed).
* Pointer to sample buffer.
* Pointers to any other persistent GPU data.

The GPU may need the following local state preserved across blocks:
* Phase of each partial. This may be needed when a parameter is changed that effects a partial's frequency - for example, the detune knob. We want to compute cos(integral from 0 to t of w(T)dT where w(T) is the instantaneous frequency at time T). I think this is an O.K. detail to implement at a later date.
