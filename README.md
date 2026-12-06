# PostCraft AI

**Turn Your Work Into Your Next LinkedIn Post.**

PostCraft AI is a full-stack AI LinkedIn content studio built with Next.js (App Router + TypeScript), Tailwind CSS, and SQLite. Upload a screenshot, certificate, achievement, dashboard, or event photo—AI vision inspects what is genuinely visible, lets you verify or add missing details to prevent hallucinations, and generates three distinct LinkedIn posts ready to refine, score, and copy.

---

## Core Workflow

1. **Upload** — Drag & drop, browse, or paste (`Ctrl+V`) a `PNG`, `JPG`, `JPEG`, or `WEBP` image (validated client-side & server-side with binary magic-byte inspection). Or preview the flow immediately via **Try Sample Showcase**.
2. **Understand & Verify** — Live step-by-step analysis extracts visible text, image type, topic, achievement, technologies, organization, and date—clearly distinguishing **From image**, **Added by you**, and **Not visible** fields, and asking helpful clarifying questions if key context is missing.
3. **Choose Your Voice** — Smart post-type recommendations (`Certificate`, `Project Showcase`, `Technical Post`, etc.), tone selection, target audience, length, emoji level, hashtag count, and CTA.
4. **Craft, Score & Refine** — Generates three structurally distinct posts (**Professional**, **Storyteller**, **Creator**) with an AI-generated writing quality score (`0–100`), inline editor, quick actions (`Improve Hook`, `Make Shorter`, `Remove Emojis`, etc.), conversational `Ask PostCraft` assistant, one-click clean clipboard copy, and persistent History.

---

## Tech Stack

- **Framework**: Next.js 16 (App Router, React 19, TypeScript)
- **Styling**: Tailwind CSS v4 + custom Editorial Craft Studio design tokens
- **Validation**: Zod + magic-byte binary image verification
- **AI Layer**: Server-side provider abstraction supporting **Google Gemini** (`gemini-2.5-flash`), **OpenAI** (`gpt-4o`), and **OpenAI-compatible** vision endpoints
- **Database**: Local SQLite via Node.js built-in `node:sqlite` (`DatabaseSync`)
- **Testing**: Vitest

---

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env.local` and add at least one AI provider key:

```bash
cp .env.example .env.local
```

Supported providers in `.env.local`:
- **Google Gemini**: `GEMINI_API_KEY=...` (optional `GEMINI_MODEL=gemini-3.5-flash-lite`)
- **OpenAI**: `OPENAI_API_KEY=...` (optional `OPENAI_VISION_MODEL=gpt-4o`, `OPENAI_TEXT_MODEL=gpt-4o`)
- **OpenAI-Compatible**: `AI_BASE_URL=...`, `AI_API_KEY=...`, `AI_VISION_MODEL=...`, `AI_TEXT_MODEL=...`

> **Security**: API keys are read strictly on the server inside Next.js Route Handlers and are never exposed to browser JavaScript.

### 3. Run locally
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

### 4. Verify & Test
```bash
npm run typecheck
npm run lint
npm test
npm run build
```

---

## API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/status` | Safe AI provider status & user preferences |
| `PUT` | `/api/settings` | Save user profile & default post preferences |
| `POST` | `/api/analyze-image` | Validate image & run AI vision extraction |
| `POST` | `/api/generate-post` | Generate 3 distinct LinkedIn versions + quality scores |
| `POST` | `/api/refine-post` | Quick actions or conversational post refinement |
| `POST` | `/api/evaluate-post` | Evaluate post writing quality across 6 criteria |
| `GET` / `POST` | `/api/posts` | List or save posts in SQLite history |
| `GET` / `PUT` / `DELETE` | `/api/posts/:id` | Read, update, or delete a saved post |
