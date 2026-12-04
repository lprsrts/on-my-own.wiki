## Where the store is

What omo keeps about your sources lives in the **store**:

1. `$OMO_DIR/data/`, when `OMO_DIR` is set;
2. else `$XDG_DATA_HOME/omo/`, when that variable is an absolute path;
3. else `~/.omo/data/`.

`OMO_DIR` alone therefore moves both the settings and the store. Folders and files are created readable by their owner only. Sign-ins and settings are in the separate [[settings folder|Configuration]].

| Path | Holds |
|---|---|
| `folders/<hash of the sources folder's path>/room/` | The reading copies of one sources folder: the folder the guide sees |
| `folders/<hash>/room.json` | The folder's path, which copy came from which file or address, and each source's id and text fingerprint. Written whole, then renamed into place. Rebuilt if lost or unreadable |
| `folders/<hash>/renders/` | The folder's PDF page images shown in the terminal, read back when a passage is shown again |
| `folders/<hash>/draft.json` | Words left in the prompt when omo was quit, given back when the folder opens again |
| `web/` | The originals of web pages and PDFs, shared by every folder. A page fetched for one folder is not fetched again for another |
| `ledger.jsonl` | The ledger |
| `ledger-<time>.jsonl` | Ledgers set aside, named for when. omo does not read them |
| `backups/ledger-<day>.jsonl` | A copy of the ledger made on each day omo is opened, the last 7 days kept |
| `renders/` | Page images from before they were kept per folder. `/data` deletes them as copies nothing uses |
| `captures/` | Your files that were transcribed, each named by a hash of its content |
| `readings/` | The transcribed text of each image source, named by a hash of the image, so an image is read once for every folder |
| `pasted/` | Images pasted with ctrl+v |
| `logs/` | pi-tui's crash log, written when a line is wider than the terminal |

## The ledger

There is **one ledger per person**, `ledger.jsonl`, for every folder they open. It is append-only: one JSON event per line. Only deleting from it, which you ask for in `/data`, `/history` or `/judgements`, rewrites it (see [Deleting](#deleting)). The [[understanding graph|The Understanding Graph]] and each folder's history are rebuilt from it at every start.

### What it records

- **Queries**, each with the folder it was typed in. The same text typed again there, up to case and spacing, keeps its id and becomes the current query again. A folder's current query is its latest one in the ledger, so what you read or note is recorded under it, also after omo is opened again. A detour records the query it was typed on the way to as its `parent`, once, when it is first typed. Going back writes the parent's query again, which makes it current.
- **The guide's maps**: passages, needs and restatements, with the query they were proposed under.
- **Offered paths**, and **passages read**.
- **Your notes**, with the passage each was written on, and the transcription a note came from and whether you changed it.
- **The guide's judgements**, and **your verdicts** on them, passage by passage.
- **Sources added from outside**, by the guide with its search words and service, or by you.
- **Failed tasks**, with whether the provider returned the error. The graph ignores these. Tasks you cancel are not recorded.
- **The text of each unit pointed at**, with a little of its surroundings, the first time it is pointed at, so it can be found again after an edit.

Every event but the first line, a source and a unit's text carries the key of the folder it was written in. Events written before omo did this are taken to belong to the query written last before them.

Pointers in the ledger are lists of unit ids. **The guide's own words are never recorded.** There is no transcript of its messages anywhere.

### Format and safety

- The first line names the ledger's format.
- A ledger in another format, or with a broken line, is never read in part. At start, omo says so and offers to set it aside and begin a new one, or to quit.
- If omo stopped while writing, a cut-off last line is dropped the next time the ledger is opened.
- Two omo processes on different folders can share the ledger. Each appends its lines in one write. There is no lock between processes. A deletion writes a new ledger and puts it in place of the old in one rename; lines another omo appended to the old one meanwhile are carried over.
- Each day omo is opened, it copies the ledger into `backups/`, and keeps the last 7 copies.

### History

A folder's history is built from the ledger: one entry per query, with what was read, noted and judged under it, ordered by last activity. Fullscreen, a folder opens with its whole record replayed from the ledger; inline, with its last 10 queries in short. `/history` lists all of them as a tree of detours and takes one up again.

A folder opens where it was left:

- the paths of its current query that are still to read;
- the passage read last, so a note typed on the path list is about it;
- what was typed in it before (queries and notes), under ↑, the latest first;
- words left in the prompt at quitting, in the mode they were typed in;
- a note written but not judged, because omo was quit while it was being judged: omo says so, and `/check` has it judged.

### Moved folders

A folder's key in the store comes from its path, so a moved or renamed folder looks new. When omo opens a folder it does not know, it looks for a known folder whose path is gone and at least 80% of whose files are in this one, at the same place and of the same size. If it finds one, it asks whether this is that folder, moved. On yes, the folder's copies and its part of the ledger are given to the new path, and its history goes on there. A folder whose first path is still there is taken as a copy, with a history of its own.

Understanding does not depend on this: a source is known by its text, wherever it is.

## Managing your data

`/data` shows:

- where the store is and its size;
- the number of ledger entries;
- the ledgers set aside.

It offers:

- **Folders**: every folder the store knows, the one used last first, with its path (or that its path is gone or not known), its numbers of queries, passages read and notes, when it was last used, and the size of its copies. Picking one offers to **delete its history**, or **its history and its copies**: the reading copies, page images, and web pages it added that no other folder has.
- **Start a new ledger**, setting the current one aside.
- **Delete the ledgers set aside.**
- **Delete copies nothing uses**: page images from before they were kept per folder, web pages no folder has, and files of notes the ledger no longer has.
- **Delete the whole store.**

Sign-ins and settings are in the settings folder and stay. After anything that changes the ledger, omo opens the folder again.

### Deleting

Deleting asks again and cannot be undone. What you delete goes from the ledger for good:

- **a folder's history** (`/data`): its queries and everything done under them;
- **a query** (`/history`, pick it): with its detours, what was read and written under them, and their judgements;
- **a note** (`/judgements`, pick it): with its judgement, your answer, and the files it was read from.

The text of units and the sources that nothing left points at go too, and the daily copies in `backups/`, which still hold what was deleted, are replaced by one copy of the new ledger. Ledgers you set aside are not changed.

Understanding is shared by every folder: a passage understood in a deleted folder is no longer understood anywhere.

### Exporting

`/export [folder]`, also in `/data`, writes the open folder's record as Markdown pages, to read outside omo: as a vault in Obsidian, or in any Markdown viewer. They go in a directory named for the folder, under the place given, the one used last (`exportTo` in `config.json`), or `~/omo-export`. A place inside the folder is refused, since omo would read it as sources.

| Page | Holds |
|---|---|
| `<folder>.md` | The folder's path, your numbers as `/record` shows them, its queries as a tree of detours, your notes, and the passages met, grouped by where you stand with them |
| `Queries/<day> <query>.md` | The way to the query if it is a detour, its detours, and what happened under it in order: each passage read, in full (a PDF passage as its page, with the text read from it folded), each note, each judgement |
| `Notes/<day> <first words>.md` | Your note as written, the query it was written under, the passage it was written on, and its judgement: each passage, what it says of the note, and whether you agreed |
| `Passages/<place>.md` | The passage as it stands (a PDF passage as its page), a link to open it where it is, where you stand with it, and when it was read and judged |
| `assets/` | The page images |

Only your words, the sources' words and pointers go in: no model text. Pages link to each other with ordinary Markdown links, so the links work in any viewer and Obsidian draws its graph and backlinks from them. Pages start with a few properties (`omo: query`, `date`, `state`), which Obsidian shows and can search.

Exporting again into the same place brings the pages up to date: omo writes its pages again, and removes those it wrote before that are no longer in the record, such as a deleted note's. It keeps a list of what it wrote in `.omo-export.json` for this, and touches nothing else there, so pages of your own in the vault stay.

To back up everything omo knows about you, copy `ledger.jsonl`. The reading rooms can be rebuilt from your sources and the `web/` originals.
