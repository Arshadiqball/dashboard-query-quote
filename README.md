# dashboard-query-quote

People pasting a dashboard query from the saved panel.

The query line is copied from the panel.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dashboard-query-quote
```

Manual:

```bash
cp -r skills/dashboard-query-quote ~/.claude/skills/dashboard-query-quote
```

## Command

```bash
python skills/dashboard-query-quote/scripts/check.py check skills/dashboard-query-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
