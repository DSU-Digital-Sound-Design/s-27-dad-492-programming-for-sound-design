---
title: "Assignment: Beats"
summary: "Two tones that are almost the same. Due Wednesday 1/20."
weight: 4
---

Due **Wednesday 1/20** before class, in your [plugin portfolio](/assignments/plugin-portfolio/).
Plan on 30 to 45 minutes.

Guitarists listen for this when they tune, and synths use it to sound thick.
You'll add a second oscillator to the one from class and give it a knob for how
far apart the two are.

{{< patches dir="week-01" prefix="beats-" >}}

## 1. Predict

Answer these in your note **before** you open the patch. They're graded on
whether you answered, not whether you were right.

1. You play 220 Hz and 222 Hz together. What do you hear, and how often does it happen?
2. What changes as the gap grows from 2 Hz to 20 Hz?

Stop here and write your answers. The rest of the page gives some of them away.

## 2. Complete

Open `beats-starter.pd`. The grey areas are finished.

**A. Second tone.** Make a second `[osc~]` that plays 220 plus whatever the
`beat` slider says.

- `[r beat]` gives you the gap.
- `[+ 220]` turns the gap into a frequency. Connect to its left inlet.

**B. Add, then make room.** Add the two tones with `[+~]`. Each one reaches 1,
so think about how big the sum can get, and multiply it down so it can't go past 1.

**C. Volume.** Multiply by the volume knob, which is already built, and connect
both inlets of the output.

## 3. Change

Make it yours with one change. Some ideas:

- Add a third oscillator with its own gap.
- Send one beating pair to the left ear and a different pair to the right.
- Change 220 to another note, or build a chord that beats.

## Check yourself

- If it's silent, move each slider once. A new `[r ...]` waits for its slider to send a number.
- Beat at 2 pulses twice a second. Count it.
- Beat at 0 doesn't pulse.
- Beat at 20 sounds rough, not like two notes.
- Volume at 0 is silent, and volume at 1 doesn't distort.

## Turn in

1. Your patch, saved as `beats-yourname.pd`.
2. A note with your two predictions, what you actually heard, and what your change does.

This is graded complete/incomplete. It's complete when it loads, parts A, B, and
C pass the checks above, the note is there, and you made a change. We'll go over
a solution in class, and the answer patch goes on D2L after the one-week redo
window closes.
