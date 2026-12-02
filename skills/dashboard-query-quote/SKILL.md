---
name: dashboard-query-quote
description: "Checks that a dashboard query is copied from the saved panel. Use when writing a dashboard note."
license: MIT
---

# Dashboard query

The query line is copied from the panel.

This is for People pasting a dashboard query from the saved panel. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "Panel query sum by invoice status.",
  "line": "sum by invoice status",
  "anchor": "invoice",
  "draft": "Use sum by invoice status on the panel."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
