# Limitations

omo is early, and these are known gaps.

## Sources

- Scanned or image-only PDF pages added as a source have no text, so they cannot be pointed at. Dropped in note mode, such a PDF is transcribed.
- EPUB, PowerPoint, Word and notebooks are not read yet.
- A web page's reading copy is a conversion to Markdown, not the page's bytes.
- An image already in the sources folder is not read until you drop it in source mode. omo names such images when the folder opens.
- Code in a passage is shown without colouring.

## The guide

- Prerequisite links are the model's proposals. omo checks them for real pointers and circles, not for correctness. Agreement across queries is what makes a link hold everywhere.
- The guide's judgement of a note can point at the wrong lines. You see those lines, and you can reject them.
- Outside search results are often too specialised for the step they were searched for. A fetched source that turns out not to be useful stays in the reading room.

## Models and files

- Audio reaches only Gemini models and chat-completions models that take it (through OpenRouter, for example). The ChatGPT sign-in and Anthropic models get no audio, because their APIs have none.
- PDFs sent through the ChatGPT sign-in use the format of the public Responses API. Whether ChatGPT's own backend accepts them has not been tried.
- A HEIC or GIF photo is sent as it is, metadata included, and is not shrunk. HEIC reaches only Gemini models. PDFs and recordings are sent with their metadata too.
- The model list is pi-ai's static built-in one, OpenRouter included. No remote or personalized model catalogue is fetched.
- `models.json` cannot change a built-in provider, and keys come neither from a command nor, in `auth.json`, from the name of an environment variable.

## Sign-ins and identity

- A sign-in by device code shows the code and the address, with no key to copy the code or open the browser.
- OpenRouter gets no app attribution yet. ChatGPT (Codex) requests still say `originator: pi`, as pi-ai sets it. Signing in to xAI sends `referrer: pi`, which pi-ai sets.
- pi-ai and pi-tui still read a few `PI_*` environment variables (see [Environment variables](Configuration#environment-variables)).

## Record

- The ledger has no lock between omo processes. Each appends its lines in one write, and nothing more guards it.
- The graph's constants (`FADE`, `STRONG_AGREEMENT` and the weights) are provisional, and so is the definition of understanding.
