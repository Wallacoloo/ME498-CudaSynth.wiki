It's obvious how parameters like detune, etc, should behave when changed mid-note, but what about things like ADSR volume envelopes?

Mainly, what if the note is 1 second in, we're in the sustain phase, and the attack phase is changed to take 10 seconds - should volume be changed back to into the attack phase? Or should it only affect future stages? Or should it not even effect this note?

The first one could create some weird bumps in the amplitude - repeatedly passing the peak. The third option is the least computationally-intensive, since we can cache slopes, etc.

Later, we will add LFOs, etc. It first needs to be established if these are *global* or *local*. But either way, they *should* induce updates during a note play. However, changing the LFO frequency during a note should not create random clips - meaning that we can't just write a function, `y(t) = sin(w*t)` and update w in real-time. We have to make `y(t) = sin(integral from 0 to t of dphase(t)/dt)` and then modify dphase(t)/dt ONLY for future values.

Thus, the second option is the closest to what we want.