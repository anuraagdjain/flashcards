# Finnish Flashcards

A minimal Finnish → English flashcard app. Black-and-white monospace theme, keyboard-first, progress saved in localStorage.

## Stack

- Next.js 15 (App Router, static export)
- React 19 + TypeScript
- Tailwind CSS + shadcn/ui conventions
- Vitest
- Cloudflare Workers static assets via Wrangler

## Requirements

**Use nvm with Node 26.** The repo pins `26.13.1` in `.nvmrc`, and the toolchain (notably Vitest 4) needs it — the system Node is too old and `npm test` will fail with a `styleText` import error.

```bash
nvm install 26      # once, if you don't have Node 26 yet
nvm use 26          # do this in every new shell
node -v             # should print v26.x.x
```

## Run locally

```bash
nvm use             # picks up .nvmrc (Node 26)
npm install
npm run dev
```

Open http://localhost:3000.

## Add words

Edit `words.json` in the project root:

```json
[
  { "finnish": "hei", "english": "hello" },
  { "finnish": "vesi", "english": "water" }
]
```

- Both fields are required.
- Duplicate Finnish words are ignored (the first one wins).
- In dev, saving the file reloads the deck. New words are appended to the existing session and progress is kept.
- For a deployed build, rebuild after editing (`npm run build`).

## Add rules

Grammar rules are kept separately from the deck in `rules.json`:

```json
[
  {
    "id": "verb-type-1",
    "title": "Verb type 1",
    "body": "It ends with two vowels. Drop the last letter, which is usually a or ä."
  }
]
```

They show up on the separate `/rules` page, reachable from the **Cards / Rules / Verb types** nav in the header.

## Add verb types

Verb type notes live in their own file, `verb-types.json`, using the same shape as rules:

```json
[
  {
    "id": "verb-type-1",
    "title": "Verb type 1",
    "body": "It ends with two vowels. Drop the last letter, which is usually a or ä."
  }
]
```

They show up on the separate `/verb-types` page.

## Controls

| Key          | Action                    |
| ------------ | ------------------------- |
| Space / Enter | Flip the card            |
| ← / →        | Previous / skip           |
| 1 / A        | Mark again (learning)     |
| 2 / K        | Mark known                |
| Esc          | Close dialog              |

## Progress

Known/learning marks and the current session are saved in localStorage under
`finnish-flashcard:session:v1`. The **Reset** button clears them.

## Build & deploy

```bash
npm run build   # static export to ./out
npm run start   # build + wrangler dev (Cloudflare runtime)
npm run deploy  # build + wrangler deploy
```

The Wrangler config (`wrangler.jsonc`) serves `./out` as static assets.

## Tests

```bash
npm test
```
