# proposal-one-price

Freelancers who keep losing deals by offering three prices.

The proposal contains one dollar amount, and it is not under the floor.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/proposal-one-price
```

Manual:

```bash
cp -r skills/proposal-one-price ~/.claude/skills/proposal-one-price
```

## Command

```bash
python skills/proposal-one-price/scripts/check.py check skills/proposal-one-price/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
