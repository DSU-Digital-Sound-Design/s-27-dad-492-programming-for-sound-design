+++
title = "Compiling a Plugin"
weight = 1
outputs = ["Reveal"]
[reveal_hugo]
margin = 0.2
+++

## Compiling a plugin

{{% note %}}

- Chopper first, ten minutes: build part C from blank with them. The week 4 notes say why.
- Then open `compile-demo.pd`. It makes no sound. It's a list to look at.

{{%/ note %}}

---

## So far, plugdata is doing the work

- Your patch is a list of instructions
- plugdata reads it and plays it
- Anyone who uses your patch needs plugdata too

---

## Heavy turns the patch into a plugin

patch → **Heavy** → C++ code → VST3, CLAP, LV2

The result loads on its own. No plugdata needed.

{{% note %}}

- They don't need to read the code, but show it if someone asks. It's in the export folder.

{{%/ note %}}

---

## The catch

Heavy knows most of plain Pd.

It doesn't know the extra libraries that come with plugdata.

**Compiled Mode** outlines the objects it can't use.

{{% note %}}

- Open `compile-demo.pd` and turn on Compiled Mode. Everything on the left gets an outline.
- The right side is what to use instead. Leave it on screen for a minute so people can copy it down.

{{%/ note %}}

---

## Knobs need a range

`[r rate @hv_param 0.1 20 4]`

- `rate`: the name on the knob
- `0.1 20`: lowest and highest
- `4`: where it starts

Leave it out and the plugin still exports. The knob just isn't there.

{{% note %}}

- They've seen this since week 4. Now it matters.
- The sliders drawn in the patch don't come along. Only the parameters do.

{{%/ note %}}

---

## When it fails

Read for this line and ignore the rest:

`Don't know how to parse object "..."`

It names the object to replace.

{{% note %}}

- One bad object can print several errors, because everything connected to it complains too.
- The other common cause is a space in the folder path.

{{%/ note %}}

---

## This week

- **Wednesday:** export your tremolo and load it in REAPER
- **Friday:** fix export problems. [Project 1](/assignments/project-1-modulation/) starts
- **Due Wednesday 2/17:** [Repair](/lectures/week-5/repair/)
