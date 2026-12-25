+++
title = "Oscillators and LFOs"
weight = 1
outputs = ["Reveal"]
[reveal_hugo]
margin = 0.2
+++

## Oscillators and LFOs

{{% note %}}

- Open `tremolo-demo.pd` before class and leave it in another tab. Every idea today has a numbered panel.
- Start by playing a guitar or electric piano loop through any stock tremolo. Ask what is moving.

{{%/ note %}}

---

## The same object, two jobs

- `[osc~ 330]` is a note
- `[osc~ 1]` is a knob that turns itself
- Below about 20 Hz we call it an **LFO**

{{% note %}}

- Demo panel 1. Watch the meter swing at rate 1, then listen to it bend the pitch.
- Ask: what numbers is the meter showing? Get someone to say -1 to 1.

{{%/ note %}}

---

## Rate and depth

- **Rate:** how many swings per second, in Hz
- **Depth:** how far each swing goes
- **Target:** what it moves

Volume is the target in a tremolo. Pitch gives you vibrato.

---

## Tremolo is a multiply

**output = audio x gain**

- gain 1: unchanged
- gain 0: silent
- gain -1: full volume, upside down

{{% note %}}

- Write the gain numbers on the board. The last one is the trap that the next slide is about.

{{%/ note %}}

---

## Predict

An `[osc~ 1]` goes straight into the multiply.

How many pulses do you hear each second?

{{% note %}}

- Vote by hands before playing demo panel 2 with the scale toggle off. The answer is two.
- The LFO hits full volume at 1 and again at -1. Polarity flips, but level is all we hear.
- Turn the toggle on. Now one pulse a second.

{{%/ note %}}

---

## Scale it first

| | lowest | middle | highest |
|---|---|---|---|
| `[osc~]` | -1 | 0 | 1 |
| `[*~ 0.5]` | -0.5 | 0 | 0.5 |
| `[+~ 0.5]` | 0 | 0.5 | 1 |

Multiply sets the size. Add moves it into place.

{{% note %}}

- Fill in the middle row together before showing the last one.
- This multiply-then-add move comes back all semester. Name it: scale and shift.

{{%/ note %}}

---

## Depth

**gain = 1 - depth x LFO**

- Depth 0: gain stays at 1, so the plugin does nothing
- Depth 1: gain goes all the way to 0

{{% note %}}

- Demo panel 3. A depth knob at 0 should sound exactly like bypass. Say this out loud: it's on every self-check this semester.

{{%/ note %}}

---

## Speed it up

Past about 20 Hz you stop hearing pulses and start hearing **new pitches**.

{{% note %}}

- Demo panel 4. Sweep from 4 to 200. At a rate of 100 on the 330 Hz tone, the new pitches are 230 and 430.
- That's Friday: ring modulation, which is this without the scaling.

{{%/ note %}}

---

## This week

- **Wednesday:** build the tremolo, then turn it into an autopan
- **Friday:** ring modulator, plugin swap, start the chopper
- **Due Monday:** [Chopper](/lectures/week-4/chopper/)
