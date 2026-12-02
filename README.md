# page-size-lock

People setting a page size the API allows.

The page size is the number in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/page-size-lock
```

Manual:

```bash
cp -r skills/page-size-lock ~/.claude/skills/page-size-lock
```

## Command

```bash
python skills/page-size-lock/scripts/check.py check skills/page-size-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
