---
title: "Build: Utility Plugin"
summary: "Gain in dB, a polarity flip, mono, and pan: the plugin you'll put on every track."
weight: 2
---

## What you're building

The plain one that ships with every DAW. Gain, flip, mono, and pan are each just
a multiply with a little math in front of it.

## Patches

{{< patches dir="week-02" prefix="utility-" >}}

Build in `utility-0-start.pd`. `messages-demo.pd` is the one from the lecture:

{{< patches dir="week-02" prefix="messages-" >}}

**Wear headphones.** When plugdata runs outside a DAW, the input is your
computer's microphone, and speakers will feed back.

## Wednesday

Left audio runs down the left side and right audio beside it. Use the two test
sounds, or put the patch on a track in REAPER.

Each time you add an `[r ...]`, move its slider or click its toggle once. It has
no number until then, so the sound stops.

1. **Gain.** `[r gain]` is in dB, and a multiply wants a plain number. Add 100,
   then `[dbtorms]` converts it. Smooth it, then multiply both sides.
   Connect the two multiplies to `[s~ left]` and `[s~ right]`. For now, connect
   `[r~ left]` and `[r~ right]` straight to the output so you can hear it.
   *Check:* 0 sounds like bypass, and -6 is about half.
2. **Flip.** The toggle sends 0 or 1. Use `[* -2]` and `[+ 1]` to turn that into
   1 or -1, smooth it, and multiply the **left side only**.
   *Check:* on headphones, the "same both sides" sound stops feeling like it's in
   the middle of your head.

## Friday

Delete the two cables that go straight from `[r~ left]` and `[r~ right]` to the
output. Steps 3 and 4 go in that gap.

3. **Mono.** Find the middle with `(L + R) x 0.5`. `middle - left` is how far the
   left has to go to get there. Multiply that by `mono` and add it back to the
   left. Do the same on the right with `middle - right`.
   *Check:* turn on the "same both sides" test, mono, and flip. It goes silent.
   Why?
4. **Pan.** The left side is `1 - pan` and the right side is `1 + pan`. Use
   `[clip 0 1]` so neither goes above 1.
   *Check:* the center changes nothing, and each end silences the far side.

## Use it in REAPER

In plugdata's sidebar, add parameters named `gain`, `flip`, `mono`, and `pan`,
and set gain's range to -60 to 12 and pan's to -1 to 1. Automate pan on a loop.

## Extend it

- Add a mute that fades instead of clicking.
- Flip the right side with its own toggle.
- Your pan gets quieter on one side and stays the same on the other. Look up
  equal-power panning and try it.

## Read

- Kreidler, [*Loadbang*](http://www.pd-tutorial.com/english/index.html), the sections on order of operations
- In plugdata's documentation browser, the help for `[trigger]`: right-click the object and choose Help

## Add it to your portfolio

Save the patch in your [plugin portfolio](/assignments/plugin-portfolio/) with a
one-paragraph note. This week's entry also includes [width](/lectures/week-2/width/).
