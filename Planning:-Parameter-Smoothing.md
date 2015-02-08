Samples are split into blocks (of 512-ish; ~1.5 ms) to be computed concurrently on the GPU. Whenever the user changes a knob in the synthesizer, we have a few options:  
1. Update that value at the start of the next block, but keep it constant for this block.  
2. Keep the value constant for this block and the start of the next block, but have the next block (linearly) interpolate from the previous parameter value to the new one throughout its samples.

A quick search around the web indicates that #1 creates harsh & audible imperfections, even for blocks of size 64. Specifically, it has a big impact on filter sweeps with sharp cutoffs. So we should go with the interpolation option.