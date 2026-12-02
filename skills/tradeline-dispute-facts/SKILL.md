---
name: tradeline-dispute-facts
description: "Checks a credit-report dispute against the report line you copied. Use when writing a tradeline dispute."
license: MIT
---

# Tradeline dispute

The account name and the balance are copied from the report. No statute.

This is for People disputing one item on a credit report. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Store card account balance 0. Opened 2019.",
  "anchor": "account balance",
  "fact": "store card",
  "draft": "The store card account balance is 0 and it was opened in 2019. Please remove it if it is not mine."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
