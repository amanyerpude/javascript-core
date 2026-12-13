# Video-to-Doc Flow — V2.1 (Locked)

## You send
- YouTube link only. Nothing else.

## I do (via your Chrome)
1. New Gemini Notebook (`notebook.google.com`)
2. Add source → `Websites` → paste YouTube URL
3. WAIT until source button changes from raw URL → video title (indexed). Do not prompt before this or you get “source excluded, no access”.
4. Run single vault-format prompt (see `prompt-template.md`)
5. Pull response via DOM `innerText`
6. Verify code with `node /tmp/verify-*.js`
7. Write doc straight to mapped curriculum folder (no root staging)
8. Close agent tabs when done

## Rules
- Websites-first. No `youtubetotranscript.com` unless video is Hindi-mix/garbled or YouTube import fails.
- Never invent literals. If not stated → mark `/* not stated */` or `transcribed as-is`.
- Keep transcript quirks verbatim: `push`, `h`, `edge:69`, `CreateListFromArrayLike called on non-object`.
- One prompt only (detail + re-check + corrections in same run).

## Folder map (current)
- `this` keyword → `4. Closures, this & Function Binding/06. this keyword - Interview Questions/`
- `call/bind/apply` → `4. Closures, this & Function Binding/07. call, bind & apply - Polyfills & Explicit Binding/`
- `objects` → `5. OOP, Prototypes & Objects/04. Objects - Destructuring, Referencing & Output Questions/`
