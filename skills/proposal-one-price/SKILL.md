---
name: proposal-one-price
description: "Allows one dollar amount in the proposal, and that amount must clear the floor. Use when writing a proposal email or a one-price offer."
license: MIT
---

# Proposal with one price

The proposal contains one dollar amount, and it is not under the floor.

This is for Freelancers who keep losing deals by offering three prices. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the floor and the single price you will say.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "floor": 800,
  "proposal": "I can ship the page in two weeks for $1200, including one revision."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the proposal. One price.

Ask: Ship it, or change it?
