---
title: "Build: First Patch"
summary: "A sine wave with a volume knob and a pitch knob, running inside REAPER."
weight: 3
---

## What you're building

The smallest plugin that's still useful: a tone, a volume knob, and a pitch
knob. Every plugin this semester is this patch with more in the middle.

## Patches

{{< patches dir="week-01" prefix="sine-" >}}

Build in `sine-0-start.pd`. The finished steps appear here after class. If you
fall behind or miss the day, open the last step you finished and go on from there.

## How to patch

- Switch between **edit** and **run** mode with Ctrl+E (Cmd+E on a Mac). You build in edit mode and move knobs in run mode.
- Double-click empty space to make an object, then type its name.
- Drag from an outlet on the bottom of one object to an inlet on the top of another.
- A thick or dashed cable carries sound. A thin one carries messages.

## Steps

1. **Tone.** Connect `[osc~ 220]` to `[*~ 0.1]`, and that to both inlets of `[pd output]`.
   *Check:* a quiet, steady tone in both ears.
2. **Volume.** Double-click `[*~ 0.1]` and change it to `[*~]`. Make `[r volume]`
   and connect it to the **right** inlet of `[*~]`.
   The tone stops until you move the slider, because `[r volume]` hasn't heard a number yet.
   *Check:* the slider at 0 is silent.
3. **Smooth.** Drag the slider fast and listen for crackling. Put `[pack f 20]`
   and `[line~]` between `[r volume]` and `[*~]`.
   *Check:* fast drags sound smooth.
4. **Pitch.** Make `[r freq]` and connect it to the **left** inlet of `[osc~]`.
   Move the slider once here too. *Check:* 220 to 440 is one octave.

`[r volume]` is short for *receive*. The slider sends its number to the name
`volume`, and any `[r volume]` in the patch picks it up without a cable.

## Use it in REAPER

1. Add plugdata to a track and open your patch in it.
2. In plugdata's sidebar, add an automation parameter named `volume`. The DAW sends it to the receive with the same name.
3. In REAPER, draw an automation curve for `volume` and press play.

## If it doesn't work

| You see or hear | Try |
|---|---|
| No sound at all | Turn on DSP, the power button at the bottom of the window |
| It went silent right after you added an `[r ...]` | Move that slider once. A new receive has no number until the slider sends one. Saving and reopening the patch works too |
| Sound in one ear | Connect the second inlet of `[pd output]` |
| "signal outlet connected to nonsignal inlet" | The multiply still has a number in it. It has to be `[*~]` |
| Objects move when you drag a slider | You're in edit mode. Switch to run mode |

## Read and watch

- Sound Codex, [*Plugdata Course for Beginners*](https://youtube.com/playlist?list=PLZYD2Edyty0BfJ1RAH2heamjJGVj0TEau), the first few videos
- Kreidler, [*Loadbang*](http://www.pd-tutorial.com/english/index.html), the opening chapters

## Add it to your portfolio

Save the patch in your [plugin portfolio](/assignments/plugin-portfolio/) with a
one-paragraph note. This week's entry also includes [beats](/lectures/week-1/beats/).
