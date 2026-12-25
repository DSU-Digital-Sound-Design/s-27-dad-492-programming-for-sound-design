---
title: "Build: Ring Modulator"
summary: "The tremolo's multiply with no scaling and a much faster oscillator."
weight: 3
---

## What you're building

Multiply the sound by a sine that swings the full -1 to 1, at hundreds of cycles
per second. Every pitch in the sound splits in two: one `freq` higher and one
`freq` lower.

## Patches

{{< patches dir="week-04" prefix="ringmod-" >}}

## Steps

1. **Multiply.** Make an oscillator whose frequency comes from the freq slider,
   and multiply the audio by it. Leave it at -1..1. *Check:* at freq 1 the sound
   pulses twice a second.
2. **Mix.** Fade between the dry sound and the ring-modulated one with
   `dry x (1 - mix) + wet x mix`. Smooth the mix knob the way you smoothed depth.
   *Check:* mix 0 sounds the same as bypass.

## Predict, then listen

A 440 Hz sine goes through your ring modulator with freq at 100 and mix at 1.
Which two pitches come out? Is 440 still there?

## Swap

Trade plugins with someone. Find one setting you'd use in a track and one that
surprises you, and write both down for them.

## Read and watch

- Sound Codex, [*Plugdata Course for Beginners*](https://youtube.com/playlist?list=PLZYD2Edyty0BfJ1RAH2heamjJGVj0TEau), episode 10A (Ring Modulation)
- In plugdata's documentation browser: `3.audio.examples/E02.ring.modulation.pd`
- Puckette, [*Theory and Technique of Electronic Music*](https://msp.ucsd.edu/techniques.htm), ch. 5, the section on ring modulation
