With the Quad Universal Filter, you can filter incoming signals.

It contains four filter lines for each channel. There are 6 filter modes (knobs marked by M) to choose from: `Osc`, `Off`, `Notch`, `Low-pass`, `Band-pass`, and `High-pass`. The `Osc` mode stands for 'Oscillator' mode and is essentially a high-Q bandpass filter where signal is being fed back and looped through the filter.

The `Q-knobs` control the Q-values. For the band-pass filter it ranges from 0.7 – 10, and for the notch and low-pass filters it ranges from 1.2 – 4.

The `F-knobs` control the frequency cut-off of the filters. It ranges from approximately 8Hz to 6700Hz, except for the low-pass filter that only goes to 5000Hz.

`DF` stands for Delta Frequency and controls how the frequency is affected by the incoming signal. In the original system, this was voltage-controlled and if set to a positive value (e.g. +1), the frequency setting increased with +1.0 octave / volt. In the digital emulation, this is instead controlled by the (max) amplitude of the incoming signal, but the principle is the same. If set to positive (right), the frequency is doubled and if set to negative (left), the frequency is halved.

The frequency can also be externally controlled via the A/B buses. There are three modes for `external frequency control` (radio buttons marked on the left of the module). If put on the top-most mode (marked either with 1,2 or 3,4) the external inputs modulated said channels. If put on the bottom-most mode (through), the bus signal is simply passed through the bus. If put on the middle mode (both), it both passes the signal and modulates said channels.

In either case the A bus outlet is the combined signal of channel 1 and channel 3, while the B bus outlet is the combined signal of channel 2 and channel 4.

`Off-level` controls the amount of bypass of the input signal (i.e. how much of the filtered signal passes through). If set to the left, the signal completely bypasses while if set on the right, only the filtered signal passes through.

