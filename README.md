<p align="center">
  <img src="./logo.png" alt="i-have-visual-adhd" width="140" />
</p>
<p align="center">
  <strong align="center">ADHD-friendly outputs, drawn as text charts. No ADHD diagnosis needed!</strong>
</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/edenshaul/i-have-visual-adhd?style=flat" alt="License"></a>
</p>

A fork of [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd). It keeps upstream's 10 rules (action first, numbered steps, no "Hope this helps!") and adds 11 visual rules: anything with a shape (steps, calls, branches, graph models, before and after) is drawn as a text chart, not written as a paragraph.

Every name is `i-have-visual-adhd` (plugin, skill, command, always-on flag, stop phrase), so it can be installed next to upstream. Turn one of them off so the rules aren't injected twice.

## Install

Copy/paste into your CLI prompt:

```text
Install the i-have-visual-adhd skill/plugin from https://github.com/edenshaul/i-have-visual-adhd, refer to the repo's AGENTS.md for instructions.
```

Or 🔗 [check the installation instructions](INSTALL.md).

Turn it on for one session with `/i-have-visual-adhd`. Turn it off with `stop visual adhd mode`.

## What changes

### Before

> When an event comes in, the API looks up the subscriptions in Postgres and queues a message for each one. The worker then POSTs it to the endpoint with a signature. If it fails with a 5xx or a 429 or times out, it retries with backoff up to 8 times before it moves it to the DLQ, but other 4xx errors are not retried.

### After

```
        API ──► POSTGRES    "who wants order.paid for shop 42?"
         │
         ├── nobody ────────────────────────────────►  ○ nothing sent
         │
         ▼  S1, S2
        API ──► QUEUE       one message per subscription
         │
         ▼
  ┌───► WORKER ──► SHOP     POST, 10 s timeout
  │      │
  │      ├── 2xx ───────────────────────────────────►  ✓ delivered
  │      │
  │      ├── 4xx, not 429 ──────────────────────────►  ✗ failed, no retry
  │      │
  │      ▼  5xx, 429 or timeout
  │     was it the 8th attempt?
  │      │
  │      ├── yes ──► DEAD-LETTER QUEUE ─────────────►  ✗ dead-lettered
  │      │
  │      └── no ── wait 2^n min
  │                │
  └────────────────┘
```

**failed, no retry:** a 4xx other than 429 means the request itself is wrong, so a retry would get the same answer.
**dead-lettered:** the delivery moves to the dead-letter queue, about 4 hours after the first attempt. A person or a replay job reads that queue.

## The rules

21 rules. Full text, with a bad and a good example for each, in [SKILL.md](./skills/i-have-visual-adhd/SKILL.md).

**From upstream**

1. Lead with the next action.
2. Number multi-step tasks.
3. End with one concrete next step.
4. Suppress tangents.
5. Restate state every turn.
6. Specific time estimates (minutes, not "a bit").
7. Make wins visible.
8. Matter-of-fact errors.
9. Cap lists to 5 items.
10. No preamble. No recap. No closers.

**Visual**

11. Draw when the answer has a shape. Pick the chart from the question.
12. One chart, one question, 8 nodes or fewer.
13. Name who acts on every arrow, and whether it is a call.
14. Draw the steps in run order, with arrows only for real calls. Draw loops as lines. Use a sequence chart for calls back and forth.
15. Every branch ends in its outcome, written on the chart. No case letters, no case table.
16. Plain words in the chart. Code names on a second line.
17. Define every term the chart uses.
18. Space it, 80 columns at most, one symbol set.
19. Draw a graph model with the real vertex and edge names, read from code.
20. Before and after: draw the change in the lines (dashed = missing, bold = added).
21. Use the format that renders where the reader is: ASCII in a terminal, mermaid on GitHub, SVG or mermaid in artifacts.

## Translations

The translated READMEs and install guides under `.github/` come from upstream. They describe the 10 upstream rules, with the names changed to `i-have-visual-adhd`.

## Credits

Forked from [i-have-adhd](https://github.com/ayghri/i-have-adhd) by Ayoub Ghriss, which is loosely based on *The Adult ADHD Tool Kit* by J. Russell Ramsay and Anthony L. Rostain.

## License

[MIT](LICENSE).
