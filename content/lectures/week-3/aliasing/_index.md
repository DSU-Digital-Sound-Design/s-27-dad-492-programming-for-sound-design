+++
title = "Aliasing"
weight = 3
outputs = ["Reveal"]
[reveal_hugo]
margin = 0.2
+++

## Aliasing

Why some sounds fold back

{{% note %}}

- Ten minutes, then studio. Open `aliasing-demo.pd` in plugdata and keep the level down: these are high, thin tones.
- The patch shows your sample rate at the bottom. The numbers below are for 48,000.

{{%/ note %}}

---

## Predict

The sample rate is 48,000.

You ask `[osc~]` for 30,000 Hz. What comes out?

{{% note %}}

- Take guesses: silence, 30,000, something else. Then demo panel 1. It's 18,000.
- Some people won't hear 18,000. Move to 40,000, which comes out as 8,000.

{{%/ note %}}

---

## Half the sample rate is the limit

- You need at least two samples per cycle to catch a wave
- The highest pitch you can store is **half the sample rate** (the Nyquist frequency)
- Anything above it comes back down, as if it hit a mirror

48,000 - 30,000 = 18,000

{{% note %}}

- Demo panel 2. One sweep that only goes up, and you hear it turn around.

{{%/ note %}}

---

## Where you'll meet it

A sawtooth has partials at every multiple of its pitch.

Play one at 1,500 Hz and the 20th partial is at 30,000.

{{% note %}}

- Demo panel 3. Drag the pitch slowly with clean off. Listen for tones moving the wrong way.
- Turn clean on. It's the same pitch built from ten sines, so nothing is above the limit.

{{%/ note %}}

---

## What to do about it

- Don't make partials above the limit
- Or filter them out **before** they fold. Afterward is too late
- Or use it on purpose: a bitcrusher is mostly this

{{% note %}}

- It comes back in week 11 with distortion, which adds new partials to everything.

{{%/ note %}}

---

## Today

- Finish [meter and trim](/lectures/week-3/meter-and-trim/)
- Start the [clip light](/lectures/week-3/clip-light/), due Monday
