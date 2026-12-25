---
title: "Assignment: Clip Light"
summary: "A warning light that catches a single bad sample. Due Monday 2/1."
weight: 4
---

Due **Monday 2/1** before class, in your [plugin portfolio](/assignments/plugin-portfolio/).
Plan on 45 to 60 minutes.

Every channel strip has a red light that comes on when the level goes too high.
You'll build one that catches even a single bad sample.

{{< patches dir="week-03" prefix="cliplight-" >}}

## 1. Predict

Answer these in your note **before** you open the patch. They're graded on
whether you answered, not whether you were right.

1. One sample goes over 1 in a whole second of audio. Will the meter from class show it? Why?
2. Why does a clip light need to stay on after the clipping stops?

Stop here and write your answers. The rest of the page gives some of them away.

## 2. Complete

Open `cliplight-starter.pd`. The grey areas are finished.

**A. Overs.** Get just the part of the sound that goes past 1.

- `[clip~ -1 1]` gives you the sound with the tops cut off.
- What's left if you take that away from the original?
- Connect the result to the `[pd see]` in area A so you can watch it.

**B. Detect.** Turn "there are some overs" into a bang.

- `[env~ 1024]` puts out a number many times a second, and it's 0 for silence.
- `[> 1]` puts out 1 if that's true and 0 if it isn't.
- `[sel 1]` sends a bang from its left outlet when it gets a 1.

**C. Hold.** Four objects are waiting. Cable them so a bang turns the light on
now and off one second later.

- `[t b b]` sends two bangs, right side first.
- A message box sends what's written in it when it gets a bang.
- If `[del 1000]` gets another bang while it's waiting, it starts over. What does that do for a sound that keeps clipping?

## 3. Change

Make it yours with one change. Some ideas:

- Count the overs with `[f]` and `[+ 1]`, and add a reset button.
- Add a yellow light that comes on at -6 dB.
- Make the hold time a knob. Copy the boost slider, then change its range and send
  name in its properties.

## Check yourself

- With the test sound on and boost at 1, the light stays off.
- With boost at 8, the light comes on and stays on.
- Turn boost back down. The light goes off about a second later, not right away.
- It works on your own audio in REAPER. Leave boost at 1 and turn up the item's
  volume until it passes 0 dB. An ordinary file never does on its own.

## Turn in

1. Your patch, saved as `cliplight-yourname.pd`.
2. A note with your two predictions, what your change does, and how long you'd hold the light and why.

This is graded complete/incomplete. It's complete when it loads, parts A, B, and
C pass the checks above, the note is there, and you made a change. We'll go over
a solution in class Monday, and the answer patch goes on D2L after the one-week
redo window closes.
