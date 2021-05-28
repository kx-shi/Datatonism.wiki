The Quad Envelope Shaper is used to create envelopes similar to adsr. Some functions are similar to the [Quad Universal Filter](https://github.com/kx-shi/Datatonism/wiki/Quad-Universal-Filter-3103), namely the external control and bypass.

Also similar to the universal filter is that it has four lines for controlling the incoming signal of each channel. Attack, Hold (sustain), Release, and Off-time is controlled by the first four knobs marked `A`, `S`, `R`, and `time`. Off-time indicates the "rest" time between envelopes and starts counting from the end of an envelope. The range for all knobs are 0.01 – 10s.

`time` can be switched to the infinite position (toggle beside marked ∞). In these cases, only an external trigger can trigger the envelope. It can be triggered manually by pressing the red toggle beside the off-level knob at the bottom of each line. It can also be triggered externally by an external control signal through the A/B buses.

Furthermore, the hold (S) control also has an infinite position (toggle marked ∞) which can be switched on and off. When on, the envelope shaper has to be triggered again to continue to the release phase. *! Not yet implemented*

When using an external control signal, you can change between trigger- and track mode. This is done via the `trig/track` toggle to the left of each off-level knob. With trig-mode, an envelope is triggered when the controlling signal goes above a certain threshold (set to 0.5). In track mode, the envelope follows the envelope of the controlling signal.

Like the universal filter, there are three modes for the external controls (radio buttons marked on the left of the module). If put on the top-most mode (marked either with 1,2 or 3,4) the external inputs modulates said channels. If put on the bottom-most mode (through), the bus signal is simply passed through the bus. If put on the middle mode (both), it both passes the signal and modulates said channels.

In either case the A bus outlet is the combined signal of channel 1 and channel 3, while the B bus outlet is the combined signal of channel 2 and channel 4.

`Off-level` controls the amount of bypass of the input signal (i.e. how much of the filtered signal passes through). If set to the left, the signal completely bypasses while if set on the right, only the filtered signal passes through.

