# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (uses Turbopack + node-compat shim)
npm run dev

# Build & start production
npm run build && npm start

# Lint
npm run lint

# Tests
npm test                        # run all tests
npx vitest run src/path/to/test # run a single test file

# Database
npx prisma migrate dev          # create and apply new migration
npx prisma studio               # open Prisma GUI
npm run db:reset                # reset and re-seed database
```

**Note:** `NODE_OPTIONS='--require ./node-compat.cjs'` is prepended automatically by the npm scripts to patch Node.js module compatibility for Turbopack.

## Environment Variables

```
ANTHROPIC_API_KEY=   # If empty/unset, falls back to MockLanguageModel (no API key required)
JWT_SECRET=          # Defaults to "development-secret-key" if unset
```

## Architecture

### Virtual File System
The core data structure is `VirtualFileSystem` (`src/lib/file-system.ts`) — an in-memory tree of files with no actual disk I/O. It's serialized as JSON and stored in the `Project.data` column in SQLite. All editor, preview, and AI tool operations work against this virtual FS.

### AI Integration Flow
1. User message → `useChat()` (Vercel AI SDK) → `POST /api/chat`
2. Server calls `streamText()` with Claude Haiku 4.5 and two tools: `str_replace_editor` (patching file content) and `file_manager` (rename/delete)
3. Tool calls stream back to the client; `FileSystemContext` handles them via `onToolCall`
4. Virtual FS state updates → Monaco editor and PreviewFrame re-render

The system prompt lives in `src/lib/prompts/generation.tsx` and controls how the AI generates components.

### Context Architecture
Two React contexts drive state:
- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`): owns the `VirtualFileSystem` instance, exposes file CRUD, handles AI tool call side-effects, and saves to DB on AI finish
- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`): wraps `useChat()` and wires it to FileSystemContext tool handlers

### Live Preview Pipeline
`PreviewFrame` (`src/components/preview/`) takes JSX source from the virtual FS, compiles it in-browser via Babel (`src/lib/transform/jsx-transformer.ts`), and renders the result. No server-side compilation.

### Authentication
JWT sessions stored in secure HTTPOnly cookies (7-day expiry). `src/middleware.ts` validates sessions. Server actions in `src/actions/` handle sign-up, sign-in, sign-out, and project CRUD. Anonymous users have their work tracked in localStorage via `src/lib/anon-work-tracker.ts`.

### Mock Mode
When `ANTHROPIC_API_KEY` is absent, `src/lib/provider.ts` returns a `MockLanguageModel` that emits static component code (Counter, ContactForm, Card). This allows full UI/UX development without an API key.

### Database Schema
Two Prisma models (`prisma/schema.prisma`):
- `User`: id, email, hashed password
- `Project`: id, name, userId (nullable for anonymous), `messages` (JSON chat history), `data` (serialized virtual FS)

SQLite is used in development. The Prisma client is generated to `src/generated/prisma/`.

## Path Aliases
`@/*` maps to `./src/*` (configured in `tsconfig.json`).
