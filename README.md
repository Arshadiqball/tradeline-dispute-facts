# tradeline-dispute-facts

People disputing one item on a credit report.

The account name and the balance are copied from the report. No statute.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/tradeline-dispute-facts
```

Manual:

```bash
cp -r skills/tradeline-dispute-facts ~/.claude/skills/tradeline-dispute-facts
```

## Command

```bash
python skills/tradeline-dispute-facts/scripts/check.py check skills/tradeline-dispute-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
