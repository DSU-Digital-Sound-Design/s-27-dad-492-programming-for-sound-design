---
title: "Assignment: Width"
summary: "Fix a knob that only works sometimes, then make a stereo widener. Due Monday 1/25."
weight: 3
---

Due **Monday 1/25** before class, in your [plugin portfolio](/assignments/plugin-portfolio/).
Plan on 45 to 60 minutes. There are two small patches.

{{< patches dir="week-02" prefix="cold-" >}}
{{< patches dir="week-02" prefix="width-" >}}

## 1. Predict

Answer these in your note **before** you open the patches. They're graded on
whether you answered, not whether you were right.

1. A gain knob goes into the left inlet of `[+]` and a trim knob into the right
   inlet. Gain is at 0 and you move trim to -12. What happens to the level?
2. A stereo widener has a width knob that goes from 0 to 2. What do you expect to hear at 0?

Stop here and write your answers. The rest of the page gives some of them away.

## 2. Complete

**A. Fix the cold inlet.** Open `cold-starter.pd` and move trim. The total
doesn't change until you move gain. Fix it with two new objects.

- `[t b f]` can send the number to one place and then a bang to another. Which side goes first?
- `[f]` holds a number and sends it again when it gets a bang. Whose number has to be sent again?
- Connect the bang to `[f]`, not to `[+]`. A bang into `[+]` works in plugdata but not in an exported plugin.

**B. Width.** Open `width-starter.pd`. The middle and side are already split for you:

- middle = (L + R) / 2, which is what both sides share
- side = (L - R) / 2, which is what's different

1. Multiply the side by the width knob, which is already smoothed.
2. Turn the two back into left and right. Work it out on paper first: what's
   `middle + side`? What's `middle - side`?

## 3. Change

Make one change to the width patch. Some ideas:

- Widen only the highs: put `[hip~ 200]` on the side.
- Make a knob that fades from only the middle to only the side.
- Add a gain knob from class so you can match the level after widening.

To make a knob, copy a slider and its number box. Right-click the slider, open its
properties, and change its range and its send name. Then make an `[r ...]` with that name.

## Check yourself

- In part A, the total follows either knob, whichever one you move.
- Width 1 sounds exactly like bypass.
- Width 0 is mono: the "different sides" test plays the same thing in both ears.
- Width 2 feels wider on headphones.
- The "same both sides" test doesn't change at any width.

## Turn in

1. Both patches, saved as `cold-yourname.pd` and `width-yourname.pd`.
2. A note with your two predictions, what your change does, and one sentence explaining why the bang has to come second in part A.

This is graded complete/incomplete. It's complete when both patches load, parts A
and B pass the checks above, the note is there, and you made a change. We'll go
over a solution in class Monday, and the answer patches go on D2L after the
one-week redo window closes.
