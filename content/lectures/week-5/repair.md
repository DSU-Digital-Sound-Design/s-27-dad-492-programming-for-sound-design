---
title: "Assignment: Repair"
summary: "A patch that works in plugdata and won't export. Find out why. Due Wednesday 2/17."
weight: 3
---

Due **Wednesday 2/17** before class, in your [plugin portfolio](/assignments/plugin-portfolio/).
Plan on 45 to 60 minutes. There's no class Monday 2/15.

Someone built an autopan in plugdata and it sounds fine. They can't export it.
Make it export without changing how it sounds. You'll do this for real in Project 1.

{{< patches dir="week-05" prefix="repair-" >}}

## 1. Predict

Answer these in your note **before** you try to export. They're graded on whether
you answered, not whether you were right.

1. Open the patch with Compiled Mode **off** and read it. Which objects do you think won't export?
2. Can a patch export with no errors and still be wrong? How?

Stop here and write your answers. The rest of the page gives some of them away.

## 2. Complete

Turn on Compiled Mode and repair the patch. You're done when it exports and
REAPER shows **two** knobs, `rate` and `depth`.

- Read the error for `Don't know how to parse object`. It names what to replace.
- For each one, ask what the object does, then find one you've already used that does the same job.
- Change one thing at a time and listen after each. It should sound the same as before.
- When the errors are gone, you may not be finished. Count the knobs.

The depth knob goes from 0 to 1 and starts at 1. Rate goes from 0.1 to 10 and
starts at 1.

## 3. Change

Add one more parameter and export again. Some ideas:

- A gain knob from week 2.
- A `center` knob that shifts the whole pan to one side.
- A switch that turns the autopan back into a plain tremolo.

## Check yourself

- It loads in REAPER with plugdata closed.
- Rate 1 goes side to side once a second.
- Depth 0 sounds exactly like bypass.
- All three knobs do something, and each one can be automated.

## Turn in

1. Your patch, saved as `repair-yourname.pd`.
2. The exported plugin.
3. A screenshot of it loaded in REAPER with its knobs showing.
4. A note with your two predictions and a list of what you replaced, with what, and why.

This is graded complete/incomplete. It's complete when the plugin loads, the
checks above pass, the note is there, and you added a parameter. We'll go over a
solution in class, and the answer patch goes on D2L after the one-week redo
window closes.
