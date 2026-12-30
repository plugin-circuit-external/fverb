# fverb

A WCLAP port of [fverb](https://github.com/jpcima/fverb) by Jean Pierre Cimalando (BSD-2-Clause), a stereo variant of the plate reverb that Jon
Dattorro described in 1997. It is not an official build. The original has no tags. This is its newest commit, be9cd52 of January 2022, version 0.1.0 as
in its `getVersion()` (`fverb.dsp` calls itself 0.5).

Build: `git submodule update --init dpf`, then `scripts/build-port.sh ../fverb` in `circuit-forge`.

The original has no editor. This one has `circuit-forge`'s own (`docs/page.md` there).

**Different from the original:** a new instance starts with "Dry" at 100 % and "Wet" at 50 %, the values in the author's `fverb.dsp`. The original's plugin
starts with 0 % for both and is silent until they are turned up. "Default" in the page goes to the new values. The ranges, the sound at equal settings and
saved states are the same: one that holds 0 % loads as 0 %. With noise the output of a new instance is about 1 dB louder than the input.

## Licence

The reverb is written in Faust (`fverb.dsp`). The generated code (`plugins/fverb/dsp`) contains functions of Faust's libraries, looked up in their
version of October 2021, the one with the version numbers that the generated code names:

- by Julius O. Smith III, under the MIT-style STK-4.3 licence: `si.smooth` (which `si.smoo` calls), `fi.allpass_comb`, `fi.iir`, `fi.fir`
- by GRAME, under the LGPL with an exception that allows any licence for generated code: `si.smoo`, `si.interpolate`, `ba.if`, `ba.period`,
  `os.sinwaveform`, `de.delay`, `de.sdelay`, `ma.SR`, `ma.PI`, `ma.neg`, `ma.sub`, `pl.SR`

The Vintage mode uses the resampler of Cockos' WDL (zlib licence), changed by the original's author.

## What works

Tried by script in the kit's test page, in Chromium, WebKit and Firefox: every parameter by dragging, Bypass and Vintage by clicking, typing, double
click, saving and loading the state with the page open and after loading it anew, damaged states, and the same with the audio stopped by the host.

`module.wasm` was compared with the original, built natively without `-ffast-math` and with the same maths library: 16 scenes of 8 s with default,
random and moving settings at 22.05, 44.1, 48, 96 and 192 kHz. Apart from the repairs below they are the same to the bit, or differ by less than -300 dB.
The original's own builds use `-ffast-math`. Such a build differs from that by -90 to -8 dB, most with a deep modulation.

## What was repaired

- The original wrote past its memory with blocks of more than 256 samples, and in Vintage mode at sample rates below 29.8 kHz.
- When Vintage was switched on, the first few samples could come from the wrong buffer, a click of up to -11 dBFS. With blocks of a single sample
  the Vintage mode lost samples all the time. It now sounds the same with any block size, but for rounding.
- Nothing allocates memory on the audio thread any more. Switching Vintage did, and calculated a sine table there.
- One infinite or not-a-number input sample silenced the reverb until the next restart. Such samples count as 0 now, and input beyond 40 dBFS is cut
  there. A bypassed plugin still passes on what it gets.
- The output ends at 40 dBFS. Some hosts take more for a fault and silence it.
- What has faded below 1e-20 is set to 0: WebAssembly can't switch off the slow arithmetic with denormal numbers, as the original does.

## As in the original

- With "Decay" at 100 % the sound never ends. With "Tail density" or a diffusion at 100 % it fades much more slowly.
- Switching Bypass off or Vintage on and off ends the reverb's tail at once.
- The cutoffs and the damping have a linear control here. The original marks them as logarithmic, which CLAP can't pass on.

Not tested: the page in a native host, touch.

## What was changed

- DPF is updated from 7b3b7ba to 461ea6d, which has CLAP and which the kit needs.
- A CLAP id and features in `DistrhoPluginInfo.h`.
- `PluginFverb.cpp` and `.hpp`, for the repairs and the start values above. "Dry" and "Wet" start at their set values when the audio starts. In the original
  they fade in over 5 ms if the sample rate is 44.1 kHz or hasn't changed.
- `plugins/fverb/dsp/Fverb.cpp`: `flush` in `compute`, and the sine table is made in the constructor. The second is also in
  `scripts/architecture/generic.cpp`; generate the file anew, and the first is lost.
- The original's workflow is gone. New are this folder, our workflow, and a line in the README.
