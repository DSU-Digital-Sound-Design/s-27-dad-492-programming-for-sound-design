---
title: "Build: Meter and Trim"
summary: "Measure how loud a sound is, then match it to a target with one click."
weight: 2
---

## What you're building

A meter, a trim knob, and a **match** button that reads the meter and sets the
trim for you. It's a small version of the gain-staging plugins people put first
on every track.

## Patches

{{< patches dir="week-03" prefix="trim-" >}}

Build in `trim-0-start.pd`. The demos from lecture:

{{< patches dir="week-03" prefix="digital-" >}}
{{< patches dir="week-03" prefix="aliasing-" >}}

**Wear headphones.** Outside a DAW, the input is your microphone.

## Steps

Turn on **test sound**, and turn **input** down to pretend it's a quiet file.

1. **Meter.** Connect the input to `[env~ 4096]`, then `[- 100]`, then a slider
   and a number box. Copy those two from the output meter, so the range is already right.
   *Check:* the number holds nearly still on the test sound.
2. **Trim.** Build the gain knob from week 2: `[r trim]`, `[+ 100]`, `[dbtorms]`,
   and a multiply. Send it to both output inlets and to the output meter.
   Move trim once to wake it up.
   *Check:* trim at 6 makes the output meter read 6 higher.
3. **Match.** The trim you need is `target - level`. `[f]` holds the latest level
   in its cold inlet until the button sends a bang. Then flip it with `[* -1]`,
   add the target, and limit it with `[clip -24 24]`. Send the result to
   `[s trim-set]`, which moves the trim slider.
   Move target once before you click. Until you do, the patch treats it as 0 and the
   trim jumps up.
   *Check:* click match, and the output meter lands on the target.
4. **Smooth.** Put `[pack f 50]` and `[line~]` before the multiply.
   *Check:* match glides instead of jumping.

## Think about it

- Click match while nothing is playing. What does it ask for, and what stops it?
- Move the target after matching. Why doesn't the trim follow?
- `[env~ 4096]` averages about a tenth of a second. Try 512 and 16384. Which one would you want for drums?

## Extend it

- Add a second meter for the right side.
- Make a peak meter. You'll need to keep the biggest value you've seen.

## Read

- Puckette, [*Theory and Technique of Electronic Music*](https://msp.ucsd.edu/techniques.htm), ch. 1

## Add it to your portfolio

Save the patch in your [plugin portfolio](/assignments/plugin-portfolio/) with a
one-paragraph note. This week's entry also includes the [clip light](/lectures/week-3/clip-light/).
