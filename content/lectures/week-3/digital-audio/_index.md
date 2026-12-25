+++
title = "Digital Audio"
weight = 1
outputs = ["Reveal"]
[reveal_hugo]
margin = 0.2
+++

## Digital audio

{{% note %}}

- Start with the width assignment: build B2 from blank with them, since that's where the algebra gets skipped.
- Open `digital-audio-demo.pd`. Four panels, in the order of these slides. One on at a time.

{{%/ note %}}

---

## Sound as a list of numbers

- Measure the level thousands of times a second
- Each measurement is a **sample**
- How many per second is the **sample rate**: usually 44,100 or 48,000

{{% note %}}

- Demo panel 4. Start at 24000 and pull the slider down while they watch the steps get wider and hear it get rough.
- Ask what else in their life they've heard that sounded like this. Old games and samplers.

{{%/ note %}}

---

## Samples go from -1 to 1

- 0 is silence
- 1 and -1 are **full scale**, as loud as it gets
- Nothing in a patch stops you going past 1. The converter does

{{% note %}}

- Demo panel 2. Raise the level past 1 and watch the top go flat. Then listen.

{{%/ note %}}

---

## Decibels

| number | dB |
|---|---|
| 1 | 0 |
| 0.5 | about -6 |
| 0.25 | about -12 |
| 0.1 | -20 |

Full scale is 0. Everything quieter is negative.

{{% note %}}

- Demo panel 1. Set 0.5, then ask for 0.25 before moving it.
- Halving is always about 6 dB, wherever you start. That's why dB matches how we hear.

{{%/ note %}}

---

## Pd counts from 100

`[dbtorms]` and `[env~]` call full scale **100**, not 0.

- Into Pd: add 100
- Out of Pd: subtract 100

{{% note %}}

- They added 100 last week without much explanation. This is why.

{{%/ note %}}

---

## Predict

A sine peaks at exactly 1, so its peak is 0 dB.

What does an average meter say?

{{% note %}}

- Vote: above, below or at 0. Demo panel 3. It reads -3.
- Then turn it into a square. The peak doesn't move and the meter goes to almost 0.

{{%/ note %}}

---

## Peak and average

- **Peak:** the single biggest sample. It tells you if you're clipping
- **Average (RMS):** the level over a short window. It's closer to how loud it sounds

`[env~]` gives you the average.

---

## This week

- **Wednesday:** build a meter, then a button that matches any file to a target level
- **Friday:** aliasing, then finish
- **Due Monday:** [Clip light](/lectures/week-3/clip-light/)
