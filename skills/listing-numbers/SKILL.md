---
name: listing-numbers
description: "Rent, beds, and any other number in the note must appear in the listing. Use when taking notes on an apartment, a rental, or a house listing."
license: MIT
---

# Apartment listing numbers

Every number in the note is in the listing. Flags you record are copied from the listing.

This is for People touring a place and writing down what the ad said. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the listing. Notes may not upgrade the rent or the bedroom count.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "listing": "2 bed. Rent $1800. No laundry in the unit.",
  "note": "2 bed at $1800.",
  "flags": [
    "No laundry in the unit"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note next to the listing lines you used.

Ask: Ship it, or change it?
