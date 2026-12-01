# motorpool-ai

An agentic knowledge base for WW2 military vehicle mechanics and restorers. Original War Department technical manuals, extracted into structured data and answerable with citations — like a veteran mechanic who's read everything.

## How it works

```
Manuals (PDF) → pipeline (extract + structure via Claude) → kb/*.json → agent & web app
```

- **`pipeline/`** — PDF → text → Claude extraction → validated KB entries. See `pipeline/README.md`.
- **`kb/`** — the knowledge base: JSON entries with type, source citation (manual §/page), and confidence level. This is the product.
- **`core/`** — shared TypeScript: `searchKb` (keyword retrieval), `runAgent` (the tool-use loop) and the system prompt. Used by the CLI, the web app and the evals, so they can't drift apart.
- **`agent/`** — "the Shop Foreman": CLI answer agent with retrieval + citations. Refuses to answer from model memory — a wrong torque spec is worse than no answer. Tests: `npm test`. See `agent/README.md`.
- **`web/`** — Next.js app: browsable KB + Ask the Foreman chat. See `web/README.md`.
- **`evals/`** — golden question set + runner that scores retrieval and answers separately (`npm run evals -w evals`).

## Answering a question

```
browser (page.jsx)            route.js                  runAgent (core)              Claude
──────────────────            ────────                  ───────────────              ──────
keeps the chat in state
sends the whole chat   ──►    rate limit (10/10min/IP)
                              validate: plain text,
                              1000 chars/question,
                              30k chars, 20 messages
                              ──────────────────────►   send chat + search_kb tool ──►
                                                                                ◄──  tool_use: query it chose
                                                        searchKb(query) → entries ──►
                                                                                ◄──  end_turn: answer + citations
                                                        (max 5 rounds)
receives { answer }    ◄──    200 { answer }      ◄──   { ok, answer, searches }
```

- **Claude picks the search words; our code runs the search.** Claude never sees the KB except through `search_kb` results.
- **`stop_reason` drives the loop:** `tool_use` → run the search and call again; `end_turn` → return the text.
- **Claude is stateless:** every call re-sends the whole conversation, including tool requests and results. That's why the route caps the history size — it bounds the cost per request.
- **The browser owns the chat history**, so the server treats it as untrusted: only `user`/`assistant` plain text, so a client can't fake tool results or answers.
- **`searches` is a log, not sent to the browser.** The evals use it to check retrieval (did search find the right entry?) separately from the answer (did it state the right fact?).
- **`sources/`** — extracted manual text (regenerable, kept for provenance).

`Manuals/` (source PDFs, ~111MB) is gitignored — the manuals are US public domain and freely downloadable (TM 9-803 etc.).

## Quick start

```bash
cd web && npm install && npm run dev        # browse works immediately
# set ANTHROPIC_API_KEY for /ask and the extraction pipeline
```

## Ground rules

- Every KB fact carries its citation; extraction skips OCR-garbled values rather than guessing (see `skipped` arrays)
- Verify anything from this KB against the original manual before working on a real vehicle

Project log: `NOTES.md` · Brief: `PROJECT_BRIEF.md`
