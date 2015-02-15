Computation ordering
========

There are many ways to break up the computation on the GPU side. The most obvious are:  
1. Have each thread evaluate each partial at a specific sample.  
2. Have each thread evaluate a single partial at all samples.  

It's important to note that the partial frequencies *are* detuned - they aren't necessarily multiples of some fundamental frequency.

(1) has the advantage that only one thread will access the output sample at a given time (save for delay effects that access future buffer indices).  
(2) has the advantage that it can be very efficient to calculate sequential, evenly-spaced sin/cos values (exp(i*w(t+1))=exp(i*w)exp(i*wt), and exp(i*w) can be precomputed and then used for every sequential sample). But then each thread tries to access the same memory location 44100 times per second. Given 256 partials, that's 11 million atomic operations / second. A bit of research indicates that there IS an atomicAdd [operation](http://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#atomic-functions) for floats, but that atomic instructions take at least 4 times as long when 8 threads are competing for it ([source](http://stackoverflow.com/questions/22367238/cuda-atomic-operation-performance-in-different-scenarios)).

3\. We could modify (2) to operate in an interleaved mode; say we have 255 partials and 512 samples, then partial 0 begins computing at sample index 0, partial 1 @ index 2, ... partial 255 @ index 510, and they loop around. This is a bit of added complexity though.

4\. We could modify (2) to take two passes: first, each partial is evaluated at all samples, but stored in its own buffer (so for a block of 512 samples and 256 partials, we have 131k buffered floats per block). Then, all these buffers are merged by 512 threads operating on specific samples. This uses up a very good deal of memory though.

5\. We can use (1), but try to avoid calculating sincosf() for every partial by using more efficient routines. For example, calculate exp(iw) for each partial frequency, w, and then compute each partials next value using a complex multiplication, as in (2), but where the multiplicand is obtained via indexing the table. This again uses a lot of memory, and actually *harms* performance if we have to recalculate this table from block to block (as is the case when the detune parameters change).

6\. We can use (2) along with a value reduction formula like the ones described [here](http://supercomputingblog.com/cuda/cuda-tutorial-3-thread-communication/). At the end of each sample calculation, and given 256 threads, than the lower 128 threads add their output to the upper 128 threads. Next, the lower 64 threads add their output to the next 64 threads, and so on, until there's only 1 thread left - that is the actual output. One downside to this approach is that it puts the majority of threads idle for some portion of time. It also makes things a bit different when the number of threads differs from the number of partials.

(6) seems to be the best answer. Each sample is still computed in order (unlike 3), and memory access is controlled.

Transformations in the frequency domain
========

Each effect operates on a single partial and at a single time (save for delay). After we've applied any detuning, then the phase of our wave is not changed by the effects. The only things changed are **partial volume** and **stereo pan**. In fact, the only planned effects that operate in stereo mode are the stereo pan and the delay, both of which could be placed at the end of the effect chain. Both of them work in the idea of panning a mono channel by an angle, rather than performing operations on individual channels. Thus, it makes more sense to store this information as a volume and a stereo pan (magnitude and angle), rather than a left-channel volume and a right-channel volume (component form), until the point at which partials are converted into the time domain.

In summary, the only information that an effect can transform is **volume** and **stereo pan** (power, angle).

Evaluating Successive Sine Values
========

[this](http://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#arithmetic-instructions) table lists some instruction throughputs. It appears that sine/cosine computations are 4-8 times slower than a multiply/add/multiply-add. But this is only if using the `__sinf`/`__cosf` primitives, **not** the `sinf` and `cosf` standard library functions. The reason is that `sinf` performs to maximum precision across the entire input range, whereas `__sinf(x)` essentially calculates the sine of `x % PI` where PI is a fixed-length constant (explained [here](https://devtalk.nvidia.com/default/topic/513927/__device__-and-__host__-qualifiers-in-same-function/)). So `__sinf` accumulates some phase error for large inputs, though it will still return a result for all inputs.

We have two obvious ways to evaluate successive sine values.  
1. Calculate the phase function, `phi(t)`, and then evaluate `__sinf(phi(t))` at every point.  
2. Calculate `s_0=e^(i*phi(t0))` and `s'=e^(i*phi'(t0))` and then `s_n = s'*s_(n-1)`.  

Assuming `phi(t)` is linear, then option 2 reduces to 1 complex multiply per value (4 MACs). Option 1 reduces to 1 MAC and 1 __sinf, which is equivalent to 5-9 MACs.

Additionally, option 1 is much less serial, and so generalizes *very* well to increased parallelism. However, evaluating sine on a CPU can take a disproportionate amount of time.

Overall though, I think it's best to stick with (1) as much as possible for simplicity's sake & to aid in parallelism.