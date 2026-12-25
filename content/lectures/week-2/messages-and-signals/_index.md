+++
title = "Messages and Signals"
weight = 1
outputs = ["Reveal"]
[reveal_hugo]
margin = 0.2
+++

## Messages and signals

{{% note %}}

- Today is slides and lab in one class. Keep this to 15 minutes.
- Open `messages-demo.pd` before class. Every idea has a numbered panel.
- Go over beats first if you have five minutes: open `beats-answer.pd` and build part A from blank.

{{%/ note %}}

---

## Two kinds of cable

| | Message | Signal |
|---|---|---|
| **Runs** | once, when something happens | on every sample, all the time |
| **Looks like** | a thin cable | a thick or dashed cable |
| **Objects** | `[+]` `[*]` `[r]` | `[+~]` `[*~]` `[osc~]` |

The tilde means signal.

{{% note %}}

- Demo panel 1. Drag the number, then stop. Point at the meter, which never stops.
- Ask: which one is a knob, and which one is audio?

{{%/ note %}}

---

## Getting from one to the other

`[line~]` takes a message and puts out a signal.

That's why it smooths a volume knob: it fills in every sample between two
messages.

{{% note %}}

- They used this in step 3 on Friday. This is the reason it worked.

{{%/ note %}}

---

## Predict

`[+]` has a 5 on its left side and shows 5.

You send 10 to the right side. What does it show?

{{% note %}}

- Vote, then demo panel 2. Click 5, then 10. It still shows 5.
- Click 7. Now it shows 17.

{{%/ note %}}

---

## Hot and cold

- The **left** inlet is hot: it stores the number **and** calculates
- Every other inlet is cold: it only stores

If a knob does nothing until you move a different knob, look for a cold inlet.

---

## `[t b f]` controls the order

- `[t]` is short for *trigger*
- One thing goes in, several come out
- They come out **right to left**

{{% note %}}

- Demo panel 3, with the console open. Click 42 and read the two lines.
- b means bang, which is "do it now" with no number. f means float, which is a number.

{{%/ note %}}

---

## The fix

1. The number goes to the cold inlet
2. Then a bang makes the hot side send its number again

`[f]` holds the hot side's number so there is something to send.

{{% note %}}

- Demo panel 4. Click 5, 10, 20 and the answer updates every time.
- If someone connects the bang straight to `[+]`, it works in plugdata. The exporter ignores it, so use `[f]`.

{{%/ note %}}

---

## Today and Friday

**Utility plugin:** gain, flip, mono, pan

- **Today:** steps 1 and 2
- **Friday:** steps 3 and 4, then automate it in REAPER
- **Due Monday:** [Width](/lectures/week-2/width/)
