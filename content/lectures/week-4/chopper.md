---
title: "Assignment: Chopper"
summary: "A tremolo that switches on and off. Due Monday 2/8."
weight: 4
---

Due **Monday 2/8** before class, in your [plugin portfolio](/assignments/plugin-portfolio/).
Plan on 45 to 60 minutes.

A chopper is a tremolo with a square LFO: the sound is either on or off. You'll
build the square wave, get rid of the clicks it makes, and give it a depth knob.

{{< patches dir="week-04" prefix="chopper-" >}}

## 1. Predict

Answer these in your note **before** you open the patch. They're graded on
whether you answered, not whether you were right.

1. At a rate of 4 and a width of 0.25, how long is each burst of sound, in milliseconds?
2. The gain jumps from 0 to 1 between one sample and the next. What will that sound like, and why?

## 2. Complete

Open `chopper-starter.pd`. The grey areas are finished.

**A. Gate.** All the objects are there. Cable them so the result is 1 while
`[phasor~]` is below the width and 0 the rest of the time.

- `[phasor~]` ramps from 0 to 1 over and over.
- You want a number that is positive while the ramp is below width. What do you get from `width - ramp`?
- `[*~ 10000]` then `[clip~ 0 1]` turns "a little above zero" into 1 and "a little below zero" into 0.
- To hear it before parts B and C are done, connect the gate to the multiply's right inlet.

**B. Smooth.** Add one object between A and C that rounds off the corners of the
gate. Connect it to the `smooth` slider.

**C. Depth.** Add the math so depth 0 is bypass and depth 1 is a full chop. Then
connect it to the multiply, and remove the test cable from part A.

## 3. Change

Make it yours with one change. Some ideas:

- Run two gates at different rates and multiply them together for a rhythm.
- Chop the left and right channels at different widths.
- Let a second, slower LFO move the width.

## Check yourself

- Rate 4 gives four bursts a second. Count them.
- Width 0.1 gives short, tight bursts. Width 0.9 has only small gaps.
- Smooth at 1005 clicks. Smooth at 40 doesn't.
- Depth 0 sounds exactly like bypass.
- Every control does something, and nothing gets louder than the dry sound.

## Turn in

1. Your patch, saved as `chopper-yourname.pd`.
2. A note with your two predictions, what your change does, and the smooth setting you'd ship as the default and why.

This is graded complete/incomplete. It's complete when it loads, parts A, B, and
C pass the checks above, the note is there, and you made a change. We'll go over
a solution in class Monday, and the answer patch goes on D2L after the one-week
redo window closes.
