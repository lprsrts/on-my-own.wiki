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

`/export [folder]`, also in `/data`, writes your whole record as an Obsidian vault: a document of what you understand, to read and see outside omo. Each folder omo has a history in is a folder of the vault, and Obsidian's graph view draws your understanding: your notes, the passages you understood, read or were judged against, what they rest on, and what is next. It goes to the place given, the one used last (`exportTo` in `config.json`), or `~/omo-export`; open that place as a vault in Obsidian. A place inside a folder omo reads is refused, since omo would read it as sources.

| Note | Holds |
|---|---|
| `<folder>/<folder>.md` | What I understand there: the passages you understood, each with the notes that say it in your words; those you read but have not shown in your own words; those that faded, worth reading again; those a note you accepted went against; the next steps of each query; then your notes, your queries as a tree of detours, and the sources |
| `<folder>/sources/<file>.md` | Where the source is, and its passages in the order they stand in it, each with where you stand |
| `<folder>/passages/<title> (<file> p.<page>).md` | The passage as it stands (a PDF passage as its page, its text folded), a link to open it where it is, your notes that say what it says (in your own words), its relations, and when it was read and judged |
| `<folder>/queries/<query>.md` | The query it is a detour on the way to, your way along its map (the passages you met and the next steps, with where you stand, and how many are not reached yet), and what happened under it in order |
| `<folder>/notes/<first words>.md` | Your note as written, the query it was written under, the passage it was written on, and its judgement: each passage, what it says of the note, and whether you agreed |
| `<folder>/assets/` | The page images |

A passage is named by the words it sits under in its source, and the source: in Markdown and web pages the heading above it, in a PDF the numbered section heading above it on its page or else the page's title (the line in the largest type, leaving out a course name that heads most pages), in a plain file the nearest short line standing alone above it. A passage with none of these, such as an article's opening paragraph, is named by its first words. Only your words, the sources' words and pointers go in: no model text.

The passages are yours: those you read, wrote on or were judged against, and the next steps of each query, the first three its map offers now that all they need is read or understood (`omo/next`). The rest of a map is the guide's suggestion, not your understanding, and stays out. A passage is understood when a note of yours that you accepted says what it says; that note is its understanding in your own words. Notes link to each other with wikilinks under `## Relations`, which are the graph's edges: a passage is in its source, needs first the passages the guide found it needs (with how many queries found the step), is needed by those that need it, states the same as those that state the same, and is on the way to the queries whose maps hold it, or is the next step on the way. A passage in two folders' sources belongs to the first that met it, the open folder first. One whose source is no longer in any folder is kept as the record quoted it.

Notes carry properties (`type`, `tags`, `state`, `date`), which Obsidian shows and can search. They are tagged by what they are (`omo/folder`, `omo/source`, `omo/passage`, `omo/query`, `omo/note`), and each passage by where you stand: `omo/understood`, `omo/read`, `omo/restated`, `omo/faded`, `omo/contradicted`, `omo/next`, or `omo/not-read` (met only in a judgement). When the place is not inside an Obsidian vault already and has no graph settings of its own, omo writes `.obsidian/graph.json` there, colouring the graph view by these tags; a vault's own settings are never changed.

Exporting again into the same place brings the vault up to date: omo writes its notes again, and removes those it wrote before that are no longer in the record, such as a deleted note's. It keeps a list of what it wrote in `.omo-export.json` for this, and touches nothing else there, so notes of your own in the vault stay. What an export of one folder, as omo first wrote them, left in the place is removed the same way.

To back up everything omo knows about you, copy `ledger.jsonl`. The reading rooms can be rebuilt from your sources and the `web/` originals.
