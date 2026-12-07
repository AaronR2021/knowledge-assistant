# AI Knowledge Assistant — Project Architecture Review

This document records an inspection of the existing codebase. No application code was changed as part of this review.

Audience: someone learning AI Product Engineering.

---

## Summary

This is a **brand-new Next.js starter**, not an AI Knowledge Assistant yet. `create-next-app` set up the shell. There is no document upload, login, database, vector search, or LLM wiring.

Think of the app as one Next.js process that can do two jobs later:

1. **Frontend** — pages the founder sees in the browser
2. **Backend** — API routes that run on the server (not built yet)

Right now only the frontend shell exists. The home page is still the default “To get started, edit `page.tsx`” template.

### Stack that is already installed

| Piece | Version | Role |
| --- | --- | --- |
| Next.js (App Router) | 16.5.0 | Routing, pages, future API routes |
| React | 19.3.1 | UI |
| TypeScript | 5 | Types |
| Tailwind CSS | 4.3.3 | Styling |

There is **no** Prisma/Postgres, **no** Auth.js/Clerk, **no** OpenAI/Anthropic SDK, **no** upload library, and **no** vector store.

---

## Important folders and files

```
ai-knowledge-assistant/
├── src/app/           ← all routes live here (App Router)
│   ├── layout.tsx     ← wrapper for every page (fonts, <html>, <body>)
│   ├── page.tsx       ← the home page at /
│   └── globals.css    ← Tailwind + colors
├── public/            ← static files (images, SVGs)
├── package.json       ← dependencies and scripts
├── next.config.ts     ← Next.js settings (mostly empty)
├── tsconfig.json      ← TypeScript; `@/` maps to `src/`
├── eslint.config.mjs  ← linting
├── .gitignore         ← ignores node_modules, .env*, .next
├── AGENTS.md          ← notes for AI coding agents (Next.js 16)
└── README.md          ← default Next.js getting-started text
```

### What each one does

- **`src/app/`** — Next.js App Router. Folders = URLs. A `page.tsx` makes a page. A `route.ts` would make an API. You do **not** have `pages/` (the old router).
- **`src/app/layout.tsx`** — Root layout. Loads Geist fonts, sets site metadata (still “Create Next App”), wraps every page. This is where a future nav/sidebar would go.
- **`src/app/page.tsx`** — Only real UI. Server Component (no `"use client"`). Renders the starter landing page.
- **`src/app/globals.css`** — Tailwind v4 via `@import "tailwindcss"`. Theme tokens for background/foreground.
- **`public/`** — Files served as `/filename`. You have `vercel.svg`, `file.svg`, `window.svg`. The home page also asks for `/next.svg`, which is **not** in `public/`.
- **`package.json`** — Scripts: `dev`, `build`, `start`, `lint`. Very few packages.
- **`next.config.ts`** — Tailwind is wired through Turbopack CSS loaders. No upload size limits, env, or image domains yet.
- **`tsconfig.json`** — Strict TypeScript. Import alias: `import x from "@/..."` means `src/...`.
- **`.gitignore`** — Ignores all `.env*` files. Good for secrets. You still need a committed `.env.example` later so others know which keys to set.

### Not present (and you will need them)

- `src/app/api/` — API routes
- `src/components/` — reusable UI
- `src/lib/` — DB, AI, auth helpers
- `prisma/` or similar — database schema
- `middleware.ts` / `proxy.ts` — protect routes
- `.env.example` — documented secrets
- Tests

---

## How frontend and backend are organised

**Today:** everything is frontend. `page.tsx` and `layout.tsx` run as **React Server Components** on the server, then HTML is sent to the browser. There is no client-side app state, no forms that post to your own APIs, and no `route.ts` files.

**How Next.js wants you to split work:**

| Kind of file | Where | Runs | Example |
| --- | --- | --- | --- |
| `page.tsx` / `layout.tsx` | `src/app/...` | Server by default | Chat UI, dashboard |
| `"use client"` components | `src/components/` | Browser | File picker, chat input |
| `route.ts` | `src/app/api/...` | Server only | Upload, search, ask-AI |
| Helpers | `src/lib/` | Server (if they hold secrets) | Prisma, OpenAI client |

Rule of thumb: **API keys never go in client components.** The browser talks to `/api/...`; those routes talk to Postgres, embeddings, and the LLM.

---

## How API routes will work in this project

App Router APIs are **Route Handlers**. File name is `route.ts` inside a folder whose path is the URL.

Examples you will add later:

```
src/app/api/documents/route.ts   →  POST /api/documents   (upload)
src/app/api/chat/route.ts        →  POST /api/chat        (ask a question)
```

A handler looks like this:

```ts
// src/app/api/chat/route.ts
export async function POST(request: Request) {
  const body = await request.json();
  // 1. check the user is logged in
  // 2. search similar document chunks (vector search)
  // 3. call the AI model with those chunks
  // 4. return JSON (or a stream)
  return Response.json({ answer: "..." });
}
```

You can export `GET`, `POST`, `PUT`, `DELETE` from the same file. The frontend calls them with `fetch("/api/chat", { method: "POST", ... })`.

There is **no** `src/app/api` folder yet, so **no HTTP APIs exist**.

In Next.js 16, request interception for auth is documented as **`proxy.ts`** (older tutorials still say `middleware.ts`). You have neither.

---

## What we need to add

A founder product typically needs this loop:

**Upload document → extract text → split into chunks → embed → store in Postgres → user asks a question → vector search → LLM answers with sources.**

### 1. Document uploads

- UI: a client component with `<input type="file">` (PDF, DOCX, TXT).
- API: `POST /api/documents` that accepts `FormData`.
- Storage: files on disk is OK for local learning; S3/Blob is better for production.
- Parsing: `pdf-parse` / similar to turn files into text.
- Next.js: you may need a larger `bodySizeLimit` in the route or config so PDFs are not rejected.

### 2. Authentication

- Pick one: **Auth.js (NextAuth)** or **Clerk**.
- Add login page + session.
- Protect `/api/*` so one founder cannot see another’s docs.
- Store `userId` on every document and every chat.

Nothing auth-related exists today.

### 3. PostgreSQL

- Run Postgres locally (Docker) or use Neon/Supabase.
- Add **Prisma** or **Drizzle**.
- Tables you will likely need: `User`, `Document`, `Chunk` (text + embedding), `Conversation` / `Message`.
- Env: `DATABASE_URL`.
- No ORM, no DB client, no `.env` template today.

### 4. Vector search

- Enable **pgvector** on Postgres.
- On upload: chunk text → call an **embedding model** → save vectors.
- On question: embed the question → `ORDER BY embedding <=> query` (nearest neighbors) → top chunks become context.
- Prisma + pgvector needs extra setup; Drizzle/raw SQL is often simpler for vectors.

### 5. AI integration

- Server-only SDK: OpenAI, Anthropic, or similar (`OPENAI_API_KEY` in `.env.local`).
- `POST /api/chat`: retrieve chunks, then prompt: “Answer using only these excerpts. Cite sources.”
- Stream the reply to the UI (`ReadableStream` / Vercel AI SDK) so the chat feels live.
- Keep the model call on the server.

### Suggested layout when you start building

```
src/
  app/
    page.tsx                 ← chat / home
    login/page.tsx
    api/
      documents/route.ts
      chat/route.ts
  components/                ← UploadButton, ChatWindow
  lib/
    db.ts                    ← Postgres client
    embeddings.ts
    llm.ts
    auth.ts
```

---

## Issues and missing configuration

### Expected for a starter (not bugs, just empty)

- No API routes, components, lib, DB, auth, or AI packages.
- `README.md` is still the generic Next.js guide, not your product.
- Metadata title/description still say “Create Next App”.
- No `.env.example` (`.gitignore` already blocks real `.env` files — good).
- No `proxy.ts` / middleware for protected routes.
- No tests, CI, or Docker Compose for Postgres.

### Real small issues in the scaffold

1. **`page.tsx` loads `/next.svg`, but that file is not in `public/`.** The Next.js logo on the home page will be a broken image until you add the asset or remove that `<Image>`.
2. **Tailwind v4 + Next 16** is the new setup (`@tailwindcss/turbopack`). Tutorials for Tailwind 3 (`tailwind.config.js`) will not match this repo. You already have the v4 way; keep using it.
3. **No upload / AI body-size or timeout config** — you will hit this as soon as PDFs or long LLM calls are added.
4. **`AGENTS.md`** is auto-generated by `next dev`. It is for coding agents, not for founders. Safe to leave.

---

## Bottom line

You have a **clean Next.js 16 + React 19 + Tailwind 4 canvas**. Frontend and backend will live in the same repo: pages under `src/app`, APIs as `src/app/api/.../route.ts`. Almost every product capability (upload, auth, Postgres, pgvector, LLM) still has to be added as packages, env vars, folders, and routes.

A sensible first slice: env template + Postgres + a single upload API that stores a file record — then embeddings and chat.
