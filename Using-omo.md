## The screen

omo draws **fullscreen** by default, in the terminal's alternate screen, as a pager does. The header stays at the top and the prompt, path list and status line at the bottom; the record scrolls between them.

- **Scroll** with the mouse wheel or trackpad, page up and page down. **Ctrl+shift+F** searches the record. Dragging selects text and copies it. Clicking a passage's origin opens the source.
- **The whole record** of the folder is there from the start, as it happened: each query under the way it was on, every passage you read as it was shown (PDF passages as the page itself, where the terminal draws images), every note in full, and your answer to each judgement. A return to a query reads `back to: …`.
- **Pages draw as they come.** A PDF page drawn before is read back from the store. One never drawn shows its text when the folder opens and is drawn into its place after, the latest first, so a long record opens at once.
- **Quitting** leaves the terminal as it was before omo. The record stays in omo, not in the scrollback.

Images need a terminal with the Kitty graphics protocol, such as Ghostty or Kitty. In iTerm2, fullscreen shows a placeholder where an image would be, since its image protocol cannot move pictures as the view scrolls; use `/inline` there.

**`/inline`** draws in the terminal's own scrollback instead, and **`/fullscreen`** goes back. Each switches at once, keeps what you were doing, and is remembered (`"screen"` in `config.json`). Inline, the terminal keeps what scrolls off as it was drawn and omo cannot draw it again, so a folder opens with less (see below).

The screen is a scrolling history with a prompt at the bottom.

- **Each query or note** is followed by one line for each tool the model used. The line says in fixed words what the tool did, the places it read grouped by source, and how often it ran, for example `✓ read kirchhoff.md:9, 32`, `✓ searched ×2`, `✓ checked your record` or `✓ chose paths: 3 passages`. When the last step of a task is tried again, only how the last try went is shown. These lines show only *where* the model looked. Search patterns, search words and anything else the model wrote are never shown.
- **What was found** follows those lines: the paths to read, or a judgement to answer.
- **The status line** under the prompt shows:
  - the models: one name when every task uses the same model, otherwise the tasks on each;
  - what the model has cost so far in this session;
  - whether outside sources are on;
  - the keys that apply at that moment.

  On a narrow terminal the keys always fit, and the rest is cut, models first.

Inline, when a folder opens, omo shows its last 10 queries in short, oldest first. Each one lists the passages read, grouped by source (`read thesis.pdf · pages 19-23`), your notes in full, and your answer to each judgement. Below them are the paths of the latest query you still have to read. Older queries are under `/history`. When you quit, only this history stays in the terminal.

A folder opens where you left it: the paths still to read, the passage you read last (a note typed on the path list is about it), what you typed there before under ↑, and any words left in the prompt. A note left unchecked because you quit while it was being judged is named, and `/check` judges it. A folder you moved or renamed is recognised by its files, and omo asks whether to carry its history over (see [[Store and Ledger]]).

## How passages look

Passages are shown as they are in the source, never paraphrased:

| Source | Shown as |
|---|---|
| Local text or Markdown | The lines with their numbers. In Markdown, bold, italics, code and links are drawn instead of their marks, with the words unchanged |
| Web page | The text behind a bar, with a link that opens the page at the passage |
| PDF | The page region as an image where the terminal can show images, otherwise the extracted text. Its heading opens the PDF at that page |
| Image | The image, where the terminal can show it, with a link to the file |

Formulas in web pages:

- A LaTeX formula on its own lines between `$$` is drawn as an image where the terminal can show images.
- A short inline formula is written in Unicode when it fits on one line: `$G_{1}$` becomes G₁, and `$I = \frac{dQ}{dt}$` becomes I = dQ/(dt). Styles such as bold or calligraphic letters are lost, and a minus sign becomes a hyphen.
- A formula that cannot be shown cleanly stays as it is in the source.

## Paths

A query produces a list of passages, each one **step**. Only steps whose prerequisites you have covered are shown, so the first paths sit where your understanding stops.

- **Enter** on a path opens and reads it. The paths that needed it then appear, without another model call.
- **Esc** goes from the path list to the prompt. **Down arrow** on an empty prompt goes back to the list.
- **Tab** on a path starts a note on the highlighted passage, for when you already know it. The prompt's top edge names the passage, and **shift+tab** drops it.
- Right after reading, **typing** (or dropping a file) goes to the prompt as a note on the passage you just read.

A mark before a path tells you more about it:

| Mark | Meaning |
|---|---|
| `↻` | You understood it before, and it has faded since. Read it again to refresh it |
| `↩` | On a detour: the query you came from needs this passage too, so it is also on the way back |

## Detours

A query you type while the current one still has passages to read is a **detour** of it. You met a term on page 30 and want to know what it means, without losing your place.

- The guide is told it is a detour: the query you were on your way to, and the passage you read last there. It maps what you asked in the sense it has there, not the way to the first query again.
- Above the path list, the way you are on: `series resistors › Zustandsbegriff`.
- A detour is **done** when its list is empty: you read its passages, or a note you accepted covers them. omo then says `back to: …` and shows the first query's list again, with what your reading opened in it. A detour that finds nothing goes back at once.
- **`/back`** leaves a detour unfinished and goes back to the query it came from. It stays in `/history`, where you can take it up again.
- A detour can have detours of its own. Each closes back into the query it was typed on the way to.

Words you typed before in this folder are that query again, wherever it sits: they do not become a detour. With nothing left to read, new words start a query of their own.

## The prompt and its modes

**Shift+tab** cycles what plain text at the prompt is taken as. The prompt's top edge names the current mode.

| Mode | Enter does |
|---|---|
| **Query** (default) | Maps the passages that lead to what you typed |
| **Note** | Records your words as a note and has it judged against the sources |
| **Source** | Adds what you typed (a web address or a file path) as a source |

Enter on an empty prompt does nothing. **Up arrow** brings back what you typed before. Typing the same query again in the same folder, up to case and spacing, takes that query up again: it keeps its identity in the record, and repeating it does not count as new agreement.

## Notes and judgements

A note is something you write in your own words. The model checks each statement in it against your sources and matches it to passages of three kinds. omo shows them verbatim under fixed headings:

| Heading | Meaning | If you agree |
|---|---|---|
| **says the same as your note** | The passage states what your note states | The passage counts as understood |
| **says otherwise than your note** | The passage states something your note gets wrong | The passage is offered first until you read it again or show it in another note |
| **your note leaves out** | The passage covers a step toward your current query that the note skips | The passage is offered first until you read it |

Then the question appears in place of the prompt: your note again, one row per passage with its place and first words, and a line on what agreeing with each kind does. Each row starts agreed with (✓). **Space** switches the selected row between agreeing and disagreeing (✗), and its words change with it. **Enter** confirms, and **esc** disagrees with all of them. Only the passages you agree with count. A disagreement is recorded as your contest and changes nothing. A judgement that points at nothing is not shown to you.

The question's title and the words on each row are written by the notes model, in your note's own terms. For a note that point particles have no volume, the title might read *Do these say what you said about volume?*, and a row *says mass has no volume*, which turns into *doesn't say mass has no volume* when you disagree. Until those words come, usually within a second or two, the question shows fixed ones: *Do these passages match your note?*, and rows that read *says the same* / *doesn't say the same*, *says otherwise* / *doesn't say otherwise*, or *you left this out* / *not needed here*. These labels are the only text a model writes for you to read. They only ask or name what you are choosing, and never explain or say whether you are right. A title over 80 characters, a row over 60, or labels that take longer than 8 seconds are not shown, and the fixed words stay. Rows are replaced all together or not at all.

`/judgements` lists the judged notes of this folder, latest first, with what you kept of each, and lets you change your answer. The change applies as if you had given it the first time: the graph is rebuilt from the record with your final answers.

## Dropping and pasting files

A file dropped on the terminal arrives as its path, in whatever form the terminal pastes it: shell-escaped, quoted, or a `file://` address. **Ctrl+V** puts copied files in the prompt the same way. A copied image is saved as a file in the store's `pasted/` folder. Copied text is pasted as it is.

What happens next depends on the mode:

- **Note mode:**
  - Each path of a photo or screenshot (PNG, JPEG, WebP, GIF, HEIC), PDF or recording (MP3, WAV, M4A, AAC, OGG, Opus, FLAC, WebM, AIFF) is replaced, where it stands, by its **transcript**. The words you typed around it are kept: `so <dropped memo> closes the loop` becomes `so <what was said> closes the loop`.
  - Several files are read in one call.
  - The transcript lands in the prompt for you to correct. Enter keeps it as your note.
  - A copy of each file is kept in the store, and the note records which transcription it came from and whether you changed it.
- **Source mode:** dropped files are added as sources.
  - A file outside the sources folder is copied into it, as `name (2).ext` when the name is taken.
  - An image is transcribed once so it can be searched.
  - Recordings are not taken as sources.
- **Query mode:** a dropped file is not sent, and omo says which mode takes it.

## Stopping and quitting

- **Esc** or **ctrl+c** stops the model while it is working.
- **Ctrl+c** stops a task that is waiting for your answer to a judgement.
- At any other time, **ctrl+c** quits.

## Commands

Typing `/` completes commands, and their arguments as you type. Tab after a command lists its arguments. An argument typed in full runs with one enter.

| Command | What it does |
|---|---|
| `/add <web address or file>` | Adds a web page or PDF, or a local PDF, image or text file, as a source |
| `/note <text>` | Records a note in your own words and has the model judge it. `/note <path>` transcribes a file first |
| `/outside on`, `/outside off` | Turns [[Outside Sources]] on or off for this session |
| `/model` | Asks which tasks to set (all, paths, notes, transcripts, each with its current model), then opens the model selector |
| `/model map`, `/model judge`, `/model transcribe` | Opens the model selector for one task |
| `/model [task] <model>` | Sets a signed-in model named exactly (`provider/id`, or an id only one provider offers). Anything else opens the selector, already searching for it. A model that can think is followed by the thinking-level selector; esc there keeps the level |
| `/thinking` | Asks which tasks to set, then opens the thinking-level selector with the levels the model offers |
| `/thinking [task] <level>` | Sets the level if the model offers it. Otherwise omo names the levels it does offer, or says the model cannot think |
| `/login`, `/login <provider>` | Signs in to a model provider, or stores a search service's key (`brave`, `openalex`) |
| `/logout` | Removes a stored sign-in or key |
| `/history` | Lists every query of this folder as a tree, latest first, each detour under the query it came from, with how many passages it still has to read. Picking one offers to continue it, which shows it in short and takes it up again with its latest paths, or to delete it with its detours |
| `/back` | Leaves the current detour unfinished and goes back to the query it came from |
| `/check` | Has the guide judge the note left unchecked when omo was quit while judging it |
| `/fullscreen`, `/inline` | Switches between drawing fullscreen, with the whole record scrolling, and drawing in the terminal's scrollback. Remembered for the next start |
| `/judgements` | Lists judged notes. Picking one offers to change what you kept, or to delete the note with its judgement |
| `/record` | Shows how many mapped passages are understood, read, faded and contradicted, and how many of your notes have an accepted judgement |
| `/export [folder]` | Writes your whole record as an Obsidian vault of what you understand, a folder of it for each folder, at the place given, or the one used last, or `~/omo-export`; Obsidian's graph view shows the understanding graph (see [[Store and Ledger]]) |
| `/data` | Shows what omo keeps and where. Lists the folders it knows, each with its history and copies to delete; starts a new ledger; deletes the ledgers set aside, copies nothing uses, or the whole store (see [[Store and Ledger]]) |
| `/quit` | Exits |

The tasks are `map` (finding paths for a query), `judge` (checking a note) and `transcribe` (reading your files and image sources).

## From the shell

Some of omo works without opening the interface. These commands read your record, print it, and exit. They do not ask a model, and they neither read nor change your sources folders.

| Command | What it prints |
|---|---|
| `omo record` | What you understand: the passages you understood, each with your note that says it in your own words, then what you read but have not put in your own words, what faded, what a note of yours contradicted, and the next steps of each query. The same as the folder's note in an export |
| `omo history` | Your queries, newest first, each detour under the query it was on the way to, with what was read and written under each and how many passages are left to read |
| `omo folders` | The folders omo keeps a record of: where each is, whether it is still there, what was done in it, and the size of its copies |
| `omo export [place]` | Writes your whole record as an Obsidian vault, as `/export` does |
| `omo completion [zsh\|bash]` | The tab completion script for your shell (the one `$SHELL` names, if none is given) |
| `omo --help`, `omo --version` | Help, and omo's version |

`omo record` and `omo history` tell of the folder you are in, or the one given with `--folder <dir>`. In a folder omo has no record of, they tell of every folder; `--all` asks for every folder anywhere. `--json` prints any of them as JSON, for scripts and agents.

A sources folder named like a command opens with a path: `omo ./record`.

### Tab completion

Tab then completes omo's commands, their options, and folders wherever a folder goes: the folder to open, `--folder`, and the place `omo export` writes to. Load it when your shell starts. For zsh, add this to `~/.zshrc` after `compinit`:

```sh
eval "$(omo completion zsh)"
```

For bash, add `eval "$(omo completion bash)"` to `~/.bashrc`. In zsh you can instead save the script as `_omo` in a folder on `$fpath`: `omo completion zsh > ~/.zsh/completions/_omo`.
