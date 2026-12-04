omo runs on your machine and keeps everything it records on your machine. Data leaves it only in the cases below.

## What each model is sent

| Task | Sent to the model |
|---|---|
| `map` | Your query, today's date, your record (see below), and whatever the guide's tools return from the reading room of the open folder |
| `judge` | Your note, the passage it was written on, your current query, your record, and the tools' results |
| `transcribe` | The files you dropped or pasted in note mode, or an image added as a source. Photos are stripped of their metadata first (see below) |

**The record** the guide is given holds:

- pointers to what you read;
- your notes and queries;
- which passages each judgement touched and what you rejected, from the last 30 entries;
- your state for the passages of this folder;
- for passages you understand in *other* folders, where each source came from and its first 200 characters.

The guide's file tools are confined to the reading room of the open folder. They cannot read anything else on your machine, and they never start another program.

**Metadata:**

- PNG, JPEG and WebP photos are sent without their metadata: location, time, camera and text chunks.
- HEIC and GIF photos are sent as they are, metadata included.
- PDFs and recordings are sent with their metadata (a PDF's author, a voice memo's place).

## Outside search

With outside sources on (the default), the guide's **own** search words go to arXiv, Wikipedia, OpenAlex and, with a key, Brave Search. Pages it adds are fetched from their sites. **The program never sends what you typed or wrote** to a search service. The guide is told to write its own queries, aimed at the step it needs, and to keep them to the subject matter. Turn this off with `/outside off` or `"outside": false` in `config.json`.

## Model providers

- Requests go to the provider of the model each task uses, signed in with your account or key.
- Providers see `on-my-own` in the `User-Agent`. Providers that credit apps (OpenRouter) are also given the name on-my-own and the product page's address.
- ChatGPT (Codex) requests still say `originator: pi`, as pi-ai sets it.
- A consent page, such as ChatGPT's, names on-my-own.

## Keys and sign-ins

- Sign-ins and API keys are kept in `auth.json` in the [[settings folder|Configuration]], readable by you only.
- On macOS, search keys can stay in the login keychain instead.
- omo never reads pi's `~/.pi` folder.

## What omo keeps

Everything is in the [[store|Store and Ledger]], readable by you only. `/data` shows it and can delete it.
