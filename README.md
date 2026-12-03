# dmarc-policy

People setting a DMARC disposition.

The policy is reject or quarantine.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dmarc-policy
```

Manual:

```bash
cp -r skills/dmarc-policy ~/.claude/skills/dmarc-policy
```

## Command

```bash
python skills/dmarc-policy/scripts/check.py check skills/dmarc-policy/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
