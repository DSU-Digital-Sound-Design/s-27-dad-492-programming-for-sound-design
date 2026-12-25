---
title: "Lab: First Export"
summary: "Turn your tremolo into a plugin that runs without plugdata."
weight: 2
---

## What you're doing

No new patching today. You'll take the tremolo from last week, compile it, and
load it in REAPER next to the plugins you paid for.

## Before you start

- The Heavy toolchain from the [setup lab](/lectures/week-1/setup/) is installed.
- You have your finished tremolo. If yours isn't working, use this one:

{{< patches dir="week-04" prefix="tremolo-5" >}}

Here's the patch from Monday's lecture, with what to use in place of what:

{{< patches dir="week-05" prefix="compile-" >}}

## Steps

1. **Check it.** Open the tremolo and turn on **Compiled Mode**.
   *Check:* nothing is outlined.
2. **Check the knobs.** Both receives need their ranges:
   `[r rate @hv_param 0.1 20 4]` and `[r depth @hv_param 0 1 0.5]`.
3. **Save it** in a folder whose full path has no spaces.
4. **Export it.** In plugdata's main menu, choose **Compile...**. In newer
   versions it's under **Compiler**.
   <!-- TODO: check these labels once plugdata 0.9.4 is final. Read from the 0.9.3 and 0.9.4-test2 source, not clicked through. -->
   - Choose the DPF audio plugin. DPF is the kit that wraps your patch as a plugin.
   - **Patch to export** is the currently opened patch.
   - Give it your own **Project Name**, with letters, numbers, and underscores only.
   - **Export type** is Binary and **Plugin type** is Effect.
   - Under **Plugin formats**, turn on VST3 and turn the rest off. There's no AU option, and REAPER on a Mac runs VST3.
   - Click **Export** and pick a folder with no spaces in its path.
5. **Install it.** Copy the `.vst3` from that folder to your plugin folder:
   - Windows: `C:\Program Files\Common Files\VST3`
   - Mac: `~/Library/Audio/Plug-Ins/VST3` (in Finder, choose Go, then Go to Folder)
6. **Load it.** Close plugdata. In REAPER, rescan plugins, then add yours to a track.
   *Check:* it shows rate and depth, starting at 4 and 0.5.
7. **Automate depth** and play it for the person beside you.

## What's different

- Your sliders and meters are gone. The DAW draws its own knobs.
- The test sound is still inside, but there's no toggle to turn it on.
- Compare it with the patch running in plugdata. They should sound the same.

## If it fails

| What happened | Try |
|---|---|
| `Don't know how to parse object "x"` | Replace `x`. It's the only line you need to read |
| It exports, but a knob is missing | That receive has no `@hv_param` |
| It fails before it says anything about your patch | Look for a space in the folder path |
| It exports, but REAPER doesn't list it | Check that you copied the `.vst3` to your plugin folder, then rescan |

## Extend it

- Export your chopper, or the utility plugin from week 2. The utility's receives
  don't have ranges yet, so add them first.

## Read

- [Patching for Heavy](https://wasted-audio.github.io/hvcc/latest/getting-started/patching/)
- [Supported objects](https://wasted-audio.github.io/hvcc/latest/reference/objects/supported/)

## Add it to your portfolio

Save the exported plugin and the patch in your [plugin portfolio](/assignments/plugin-portfolio/).
This week's entry also includes [repair](/lectures/week-5/repair/).
