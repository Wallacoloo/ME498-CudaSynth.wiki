Part of the detune effect includes (pseudo)randomized detuning as a function of partial index.

There are two parameters for this: seed and depth. However, when adjusting the seed, changes should be **smooth**. This can be accomplished by mixing the weighted output from two different seeds. But if we have only one seed at each end of the spectrum, that's not much control. If we have multiple seeds and linearly interpolate them, then we have a more difficult time looking up the 2 seeds we should be interpolating. 

Maybe we can have 2 seeds and then our function that specifies the weight to interpolate is a function of partial index and seed value that *appears* very random, but isn't really. For example, `inter(idx, seed) = idx*seed + (idx*seed)^2 - (idx*seed)^3 ... `