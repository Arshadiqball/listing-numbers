# listing-numbers

People touring a place and writing down what the ad said.

Every number in the note is in the listing. Flags you record are copied from the listing.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/listing-numbers
```

Manual:

```bash
cp -r skills/listing-numbers ~/.claude/skills/listing-numbers
```

## Command

```bash
python skills/listing-numbers/scripts/check.py check skills/listing-numbers/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
