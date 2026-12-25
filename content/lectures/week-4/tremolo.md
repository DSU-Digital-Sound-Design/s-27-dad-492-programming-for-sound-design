---
title: "Build: Tremolo and Autopan"
summary: "Multiply a sound by a slow sine, then make the two sides move in opposite directions."
weight: 2
---

## What you're building

A tremolo turns the volume up and down with an LFO. You'll give it rate and
depth knobs, then copy part of it to make an autopan.

## Patches

{{< patches dir="week-04" prefix="tremolo-" >}}

Build in `tremolo-0-start.pd`. `tremolo-demo.pd` is the one from Monday's
lecture. The finished steps appear here after class, so if you fell behind or
missed the day, open the last step you finished and keep going from there.

## Steps

Each step fills in the numbered area with the same number. Turn on **test
sound**, or put the patch on a track in REAPER. Wear headphones: outside a DAW,
the input is your microphone. You won't hear anything until step 3.

1. **LFO.** Make a sine oscillator whose speed comes from the rate slider, and
   connect it to the `[pd see]` beside it. Set the rate to 0.5 so you can watch.
   *Check:* the meter swings from -1 to 1.
2. **Scale.** Turn -1..1 into 0..1 with one multiply and one add.
   *Check:* the second meter never goes below 0.
3. **Multiply.** Multiply the audio by your scaled LFO and send it to both
   output inlets. Use `[*~]` with no number in it, or it won't accept a signal on
   the right. *Check:* at rate 1 you hear one pulse a second. If you hear
   two, your LFO isn't scaled.
4. **Depth.** Put `gain = 1 - depth x LFO` between areas 2 and 3. Remove the old
   cable from area 2 to the multiply. *Check:* depth 0 sounds the same as bypass.
5. **Smooth.** Drag the depth slider quickly and listen for roughness. Use
   `[pack f 20]` and `[line~]` so depth glides to each new value.
   *Check:* fast drags sound smooth.
6. **Autopan.** Copy the area 4 chain for the right channel, but flip the LFO
   first. Use `[s~]` and `[r~]` instead of long cables.
   *Check:* at depth 1 the sound moves side to side, and it never disappears
   from both speakers.

## Use it in REAPER

In plugdata's sidebar, add automation parameters named `rate` and `depth`, and
set rate's range to 0 to 20. The sidebar only takes whole numbers. The DAW sends each parameter to the receive with
the same name, so `[r rate @hv_param 0.1 20 4]` picks it up. The part after
`@hv_param` is for exporting next week: minimum, maximum, default.

## Extend it

- Try `[phasor~]` in place of `[osc~]`. What has to change in area 2?
- The input is mixed to mono. Keep left and right separate all the way through.

## Read and watch

- Sound Codex, [*Plugdata Course for Beginners*](https://youtube.com/playlist?list=PLZYD2Edyty0BfJ1RAH2heamjJGVj0TEau), episodes 5 (Basic Waveforms) and 11A (Amplitude Modulation)
- In plugdata's documentation browser: `3.audio.examples/A08.beating.pd`

## Add it to your portfolio

Save the patch in your [plugin portfolio](/assignments/plugin-portfolio/) with a
one-paragraph note. This week's entry also includes the [chopper](/lectures/week-4/chopper/).
