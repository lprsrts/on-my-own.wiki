> **on-my-own is retired and no longer developed.** Its successor is [Epistegraph](https://epistegraph.com) ([GitHub](https://github.com/lprsrts/epistegraph), [wiki](https://github.com/lprsrts/epistegraph/wiki)): `uv tool install epistegraph`. These pages describe on-my-own 0.1.0, its last version.

![on-my-own](https://omo.lprsrts.com/assets/banner.webp)


**on-my-own** (`omo`) is a terminal app that keeps track of what you understand and shows you where to read next in your own sources.

You type what you want to get to, such as a question, a topic, a term, or the week of a course you need to catch up on. omo answers with **paths**: real passages from your books, PDFs, notes and web pages, in the order you need them. It starts where your understanding stops. When you write a note in your own words, omo checks it against the sources and shows you the passages that agree with it, contradict it, or cover what it leaves out.

A language model does the reasoning behind the scenes, but **you never read text the model wrote**. Every word on screen is either source text, printed by the program from the file itself, or your own words.

For example, with a folder of circuit notes and a few Wikipedia articles, you might type *Why do series resistors add?*. omo shows one line for each tool the model used, such as `✓ read kirchhoff.md:9, 32` or `✓ grep ×2`. Then it lists the passages to read: perhaps Ohm's law first, then Kirchhoff's voltage law, then the paragraph on series circuits. A step only appears once you have read the steps it needs.

## Principles

- **No model text on screen.** The model can only reach you by pointing at lines of real files: the program checks each pointer and prints those lines itself. The only exception is a transcript of your own handwriting or voice. You check and correct it before it becomes a note.
- **Your own words are the only evidence of understanding.** Reading a passage moves you along the path, but it does not count as understanding it. A passage counts as understood when a note you wrote was judged to agree with it and you accepted that judgement.
- **Every judgement waits for you.** The model's verdict on your note is put to you as the passages it points at, and you keep or reject each one. Only what you keep counts.
- **The record is yours and outlasts the model.** omo keeps one append-only record (the *ledger*) of what you searched for, read, wrote and accepted. Models can be swapped at any time, and the understanding graph is rebuilt from the ledger at each start.

## Pages

| Page | What it covers |
|---|---|
| [[Getting Started]] | Installing, signing in to a model provider, and a first session |
| [[Using omo]] | The screen, keys, the three prompt modes, notes and judgements, and every command |
| [[Concepts]] | The words used in omo and in this wiki: query, passage, step, walked, understood and the rest |
| [[The Hidden Guide]] | How the model maps a query and judges a note, its tools, its budget, and what it is told |
| [[The Understanding Graph]] | How the next steps are worked out: prerequisite links, agreement, states and fading |
| [[Sources and the Reading Room]] | Which files and pages omo reads, how they are cut into units, and what the model is sent |
| [[Outside Sources]] | Searching arXiv, Wikipedia, OpenAlex and Brave for steps your folder lacks |
| [[Configuration]] | The settings folder: `auth.json`, `models.json`, `config.json` and its `limits` |
| [[Store and Ledger]] | Where omo keeps your data, what the ledger records, and how to manage it |
| [[Privacy]] | What leaves your machine, and what each model sees |
| [[Architecture]] | How the code is organised, module by module |
| [[Development]] | Running the tests and checks, and the conventions the code follows |
| [[Limitations]] | What omo does not do yet |

## Status

omo is retired. Its last version is 0.1.0, which `npm install -g on-my-own` still installs. omo is built on [Pi](https://github.com/earendil-works/pi)'s libraries by Mario Zechner. omo is licensed under the AGPL-3.0-or-later.
