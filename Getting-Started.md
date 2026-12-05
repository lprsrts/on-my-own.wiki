## Requirements

- **Node.js 26 or later.** omo is written in TypeScript, and Node runs it directly with no build step.
- **A terminal.** Any terminal works. One that can show images (Kitty, iTerm2, WezTerm, Ghostty and others) also shows PDF pages and formulas as images.
- **An account with a model provider**, either a subscription you sign in to or an API key. Anthropic, OpenAI (including a ChatGPT sign-in), Google Gemini, OpenRouter and the other providers that [pi-ai](https://github.com/earendil-works/pi) supports all work. See [[Configuration]] for custom providers.

You do not need the `pi` app. omo uses pi's libraries, not the app, and shares nothing with it.

## Install

```sh
npm install -g on-my-own
```

This installs the `omo` command. Releases are listed on the [releases page](https://github.com/lprsrts/on-my-own/releases).

### From source

```sh
git clone https://github.com/lprsrts/on-my-own.git
cd on-my-own
npm install --ignore-scripts
npm start -- path/to/sources
```

From a checkout, Node runs the TypeScript in `src/` directly. To get an `omo` command that runs your checkout, build it once, then link it:

```sh
npm run build
npm link
```

## Open a folder

omo works on a **sources folder**: any folder holding what you study, such as Markdown or text notes, PDFs, images of slides or book pages, and code.

```sh
omo path/to/sources
# or, from a checkout:
npm start -- path/to/sources
```

`omo record` prints what you understand there without opening omo, and `omo --help` lists the other commands (see [[Using omo]]).

omo never writes into this folder on its own. It keeps reading copies of your sources in its own store (see [[Store and Ledger]]). The one exception is a file you ask it to add: that file is copied into the folder.

## Sign in

The first time, sign in to a model provider:

```
/login
```

Choose *account* (a subscription, signed in through the provider's page) or *API key*, then the provider. Sign-ins are kept in omo's own settings folder. `/login anthropic` goes straight to one provider, and the provider ids complete as you type.

omo picks a model for each task from your signed-in providers. To choose one yourself:

```
/model                                 # pick the tasks, then the model
/model anthropic/claude-sonnet-5-5     # set one model for every task
/thinking map high                     # how hard the model thinks when mapping
```

The line under the prompt shows the models in use, what the model has cost so far in this session, and whether outside sources are on.

## A first session

1. **Type a query** and press enter, for example *where should I begin*, *Kirchhoff's voltage law* or *catch up on week 4*. The model reads your folder and maps the passages that lead there.
2. **Read.** The paths appear as a list. Pick one with enter to read the passage. The passages that needed it then appear.
3. **Write a note.** Right after reading, just start typing. What you type becomes a note on that passage. Say in your own words what it means. You can also drop a photo of handwritten notes or a voice memo on the terminal (see [[Using omo]]).
4. **Answer the judgement.** omo shows the passages your note agrees with, contradicts or leaves out. Keep the ones you accept, reject the rest with space, and press enter. Passages your note agrees with now count as understood. The ones it contradicts or leaves out are offered first.
5. **Come back later.** Quit with ctrl+c or `/quit`. When you open the folder again, it shows your last queries and the paths you had not read yet.

## Next

- [[Using omo]] lists every key and command.
- [[Concepts]] explains walked, understood, faded and the other states.
- [[Outside Sources]] explains how omo finds a step your folder is missing. Outside sources are on by default; `/outside off` turns them off.
