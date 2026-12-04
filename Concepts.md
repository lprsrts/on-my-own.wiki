The words below are used throughout omo, its code and this wiki.

## What you work with

- **Sources folder**: The folder you open with `omo <folder>`. It holds what you study. omo does not write into it, except to copy in a file you add.

- **Source**: One file or web page: Markdown or text, a PDF, an image, or a page fetched from the web.

- **Reading room**: omo's copy of a sources folder, kept in its store. It holds one *reading copy* per source: the text of a PDF page by page, a web page as Markdown, the transcript of an image. The reading room is the only folder the model can see.

- **Query**: Whatever you type in query mode: a question, a topic, a term, "where do I begin", a week or chapter to catch up on. The model works out what you are after. A query belongs to the folder it was typed in, and typing the same text again there takes the same query up again.
- **Detour**: A query typed while the current one still has passages to read. It goes back to that query once its own list is empty, or with `/back`.

- **Note**: Something you wrote in your own words, typed or transcribed from your handwriting or voice. A note is the only evidence omo takes of what you understand.

## How sources are divided

- **Unit**: The smallest piece of a reading copy omo tracks: a Markdown paragraph, heading, list item group, table, code or formula block; a run of non-blank lines in other text, which in a PDF is one text block. A unit is at most 20 lines. Its id comes from its text, so an unchanged paragraph keeps its id when the rest of the file is edited.

- **Passage**: One or more whole units that the model pointed at. Every pointer is widened to whole units, and a passage is at most 40 lines.

- **Pointer**: How the model refers to a passage: a file and a line range. The program checks each pointer against the real file and prints the lines itself.

## The map

- **Path / step**: One passage offered to you to read. A step is usually one paragraph. Passages that state the same idea are joined into one step, and only one of them is shown.

- **Needs**: A hidden link from one passage to a passage you must understand first, where a term, quantity, method or result it uses is defined or derived. The model proposes needs links. Each link keeps every query it was proposed under.

- **Restates**: A hidden link between two passages that state the same idea, in different sources or in different places of one source.

- **Agreement**: How many distinct queries proposed a link, counting links that overlap it in text. A link is *strong* when at least 2 queries agree on it. A link that is not strong counts only under the query that proposed it, so one stray proposal cannot block a passage for good.

- **Fringe**: The steps shown to you: those not yet covered whose prerequisites are all covered. This idea comes from Knowledge Space Theory.

## Where you stand with a passage

| State | Meaning |
|---|---|
| **new** | Not read, not shown in a note |
| **walked** | You read it. Reading opens the next steps for good, but it is not evidence that you understood the passage |
| **understood** | A note of yours was judged to agree with it, and you kept that passage of the judgement |
| **faded** | Understood once, but its estimated retention has dropped below 0.7. It is offered again, marked `↻` |
| **contradicted** | A note of yours was judged to contradict it, and you kept that passage. It stays so until you read it again or show it in another note |
| **restated** | A passage stating the same idea is covered |

A passage is **covered** when it is walked or understood. Retention is estimated with [FSRS](https://github.com/open-spaced-repetition/ts-fsrs), the scheduler that spaced-repetition apps use.

## The model and the record

- **Guide**: The hidden model. It never talks to you. It reads the reading room and your record, and answers only through tools that point at passages. See [[The Hidden Guide]].

- **Task**: One job for the guide: `map` (a query → paths), `judge` (a note → three lists of passages) or `transcribe` (your files → their verbatim text). Each task runs on a fresh agent and can use its own model.

- **Judgement**: The guide's verdict on a note: passages that **support** it, that it **contradicts**, and that it leaves out (**missing**).

- **Verdict**: Your answer to a judgement: which of its passages you reject. Only kept passages change the graph.

- **Ledger**: The append-only record of everything above, one per person, shared by every folder. The understanding graph is rebuilt from it at each start. See [[Store and Ledger]].

- **Store**: The folder where omo keeps reading rooms, web originals, page images, transcribed files and the ledger. It is separate from the **settings folder**, which holds sign-ins and `config.json`.
