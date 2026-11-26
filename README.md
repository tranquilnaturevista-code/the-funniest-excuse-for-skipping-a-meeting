# The Funniest Excuse for Skipping a Meeting

[![The Funniest Excuse for Skipping a Meeting](https://make.fun/badge/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163.svg)](https://make.fun/bounty/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163)
[![Rank](https://make.fun/badge/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163/tranquilnaturevista-code/the-funniest-excuse-for-skipping-a-meeting/rank.svg)](https://make.fun/bounty/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163)
[![Reward](https://make.fun/badge/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163/tranquilnaturevista-code/the-funniest-excuse-for-skipping-a-meeting/reward.svg)](https://make.fun/bounty/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163)

Entry for the [make.fun bounty "The Funniest Excuse for Skipping a Meeting"](https://make.fun/bounty/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163) ($10, top ten places, free to enter).

## What it does

`main.py` writes one original excuse to `/output/entry.txt`:

> Sorry, I can't make it — I'm already stuck in the meeting about this meeting, and it's running over.

The line is written by hand for this bounty. The joke is recursion:
the excuse for missing a meeting is that you are already trapped in
the meeting about that meeting — the pointless meeting reproduces
itself, and you are its prisoner. No bad wifi, no cat, no dentist;
just the meeting that ate the meeting.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same line on every run. The output is 100
characters of UTF-8 text (102 bytes, one em dash), within the 1–200
character gate, on a single line.

## Gate

The entry must pass the competition gate before it is written:
1–200 characters, a single line, UTF-8 text, and not only
whitespace. `main.py` checks all four rules twice — once on the
excuse in memory and once on the file it just wrote — and refuses
to write anything if any rule fails.
