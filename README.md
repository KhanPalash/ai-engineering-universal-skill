# AI Engineering — Universal Agent Skill

A production-ready **SPEC-driven development** methodology and **architecture-first AI workflow** for building SaaS applications with AI agents (Claude Code, OpenCode, OpenClaude, Hermes, Cursor, Windsurf, etc.).

## 🎯 What This Gives You

| Artifact | Purpose |
|----------|---------|
| **6 SPEC files** (`.ai_engineer/`) | Shared context for ALL AI agents — eliminates hallucination, ensures consistency |
| **6-phase workflow** | Step-by-step from project init → AI features + deploy |
| **Production tech stack** | Next.js 15, Prisma, Clerk, Liveblocks, Trigger.dev, CodeRabbit, Vercel |
| **Universal commands** | `ai-eng-init`, `ai-eng-phase`, `ai-eng-stack`, `ai-eng-tasks`, `ai-eng-context` |

## 🚀 Quick Start

```bash
# 1. Create project
npx create-next-app@latest my-saas --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd my-saas

# 2. Install the stack
npm install @prisma/client @trpc/server @trpc/client @trpc/react-query @trpc/next \
  clerk @liveblocks/client @liveblocks/react @liveblocks/node @trigger.dev/sdk \
  zod react-hook-form @hookform/resolvers @radix-ui/react-* \
  class-variance-authority clsx tailwind-merge lucide-react sonner

npm install -D prisma @types/node eslint prettier husky lint-staged knip @playwright/test vitest

# 3. Initialize 6-file SPEC methodology
mkdir -p .ai_engineer
# Copy templates from SKILL.md or use: ai-eng-init

# 4. Generate types from Prisma schema
npx prisma generate

# 5. Build Phase 3 → 6
```

## 📁 The 6 SPEC Files (`.ai_engineer/`)

```
.ai_engineer/
├── SPEC.md            # Product spec: what, who, metrics, non-goals, stack decisions
├── ARCHITECTURE.md    # System design: components, data flow, folder structure, security
├── DATA_MODEL.md      # Prisma schema → end-to-end TypeScript types
├── API_CONTRACT.md    # tRPC/REST endpoints, Zod schemas, error codes
├── UI_SPEC.md         # Design tokens, Radix+CVA primitives, layout, a11y
└── TASKS.md           # Phase-based task breakdown, GitHub issue templates, DoD
```

**Key principle:** Write these **before** any code. Give them to any AI agent → consistent, hallucination-free output.

## 📦 Production Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js (latest, App Router, Server Components) |
| Language | TypeScript (latest) |
| Styling | Tailwind CSS (latest) |
| UI Primitives | Radix UI + Class Variance Authority (CVA) |
| Forms | React Hook Form + Zod |
| Database | PostgreSQL (latest, Neon/Supabase) |
| ORM | Prisma (latest, auto-generates TS types) |
| Auth | Clerk (latest, full-stack, orgs, MFA, webhooks) |
| API | tRPC (latest) / Next.js Route Handlers |
| Real-time | Liveblocks + Y.js (CRDT, latest) |
| Background Jobs | Trigger.dev (latest, durable, retries, scheduling) |
| AI SDK | Vercel AI SDK (latest, streaming, tools) |
| Deployment | Vercel (preview + prod, edge runtime) |
| Code Review | CodeRabbit (latest, AI-powered PR reviews) |
| Testing | Vitest (latest) + Playwright (latest, E2E) |
| CI/CD | GitHub Actions |

## 📋 6 Phases

| Phase | Title | Deliverable |
|-------|-------|-------------|
| 1 | Project Setup & Toolchain | Next.js, TS, Tailwind, ESLint, Prisma, tRPC, CI/CD |
| 2 | Context Prep — 6-File Methodology | All 6 SPEC files → `.ai_engineer/` |
| 3 | UI Primitives + Layout | Radix+CVA component library, dark mode |
| 4 | Auth (Clerk) + Project CRUD | Full-stack auth, orgs, tRPC CRUD, optimistic UI |
| 5 | Editor: Liveblocks Canvas | Multiplayer canvas, Y.js, presence, comments, auto-save |
| 6 | AI Features + Trigger.dev + Deploy | AI architecture/spec generators, background jobs, CodeRabbit, Vercel |

Works with **any agent** that can:
- Read markdown files from project directory
- Accept prompts like "Read `.ai_engineer/*.md` then implement..."
- Execute shell commands (`prisma generate`, `gh issue create`, etc.)

| Agent | Installation |
|-------|--------------|
| **Claude Code** | Copy `ai-engineering-universal-skill/` to `.claude/skills/` |
| **OpenCode** | Copy `ai-engineering-universal-skill/` to `.opencode/skills/` |
| **OpenClaude** | Copy `ai-engineering-universal-skill/` to `.openclaude/skills/` |
| **Hermes** | `skill_manage install ai-engineering-universal-skill` or copy to `~/.hermes/skills/` |
| **Cursor** | Copy `ai-engineering-universal-skill/` to `.cursor/skills/` |
| **Windsurf** | Copy `ai-engineering-universal-skill/` to `.windsurf/skills/` |
| **Any Agent** | Copy `ai-engineering-universal-skill/` folder to your agent's skill directory |

## 📋 Universal Commands (Work in Any Agent)

| Command | Description |
|---------|-------------|
| `ai-eng-init` | Scaffold the 6-file SPEC methodology in `.ai_engineer/` |
| `ai-eng-phase <1-6>` | Show phase details + checklist |
| `ai-eng-stack` | Print the production tech stack with versions |
| `ai-eng-tasks` | Generate GitHub issues from TASKS.md template |
| `ai-eng-context` | Copy all 6 context files to AI agent context window |

> **Note:** In Hermes, prefix with `/` (e.g., `/ai-eng-init`). In other agents, use as prompts or configure as aliases/slash commands.

## 🧠 Pro Tips

1. **AI as Architecture Partner** — Don't ask AI to code first. Feed it the 6 SPEC files, then ask for implementation.
2. **Live Context** — Keep `.ai_engineer/` in sync. Schema change → update `DATA_MODEL.md` → `npx prisma generate` → types propagate everywhere.
3. **GitHub Issues from TASKS.md** — `gh issue create` for each checkbox → trackable, assignable, reviewable.
4. **CodeRabbit = Junior Reviewer** — Catches security, perf, bugs, type errors. You review architecture.
5. **Trigger.dev > Cron** — Retries, throttling, scheduling, versioning built-in. No serverless timeouts.
6. **Liveblocks + Y.js** — Conflict-free real-time. Don't rebuild Socket.io unless massive scale.

## 🙏 Credits

- **Khan Palash** — Creator & maintainer — [KhansCreations](https://khanscreations.pages.dev/)
- **Community** — All the open-source tools that make this stack possible
---

**Star ⭐ this repo if it helps you build production SaaS faster with AI!**