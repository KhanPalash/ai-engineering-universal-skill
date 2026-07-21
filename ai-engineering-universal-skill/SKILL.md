---
name: ai-engineering-universal-skill
description: 6-file SPEC-driven methodology for architecture-first AI development workflow, production SaaS stack (Next.js 15, Prisma, Clerk, Liveblocks, Trigger.dev, CodeRabbit)
version: 1.0.0
author: Khan Palash
tags:
  - spec-driven-development
  - ai-engineering
  - nextjs
  - prisma
  - clerk
  - liveblocks
  - trigger.dev
  - coderabbit
  - architecture-first
---

# AI Engineering Universal Skill

A production-ready **SPEC-driven development** methodology and **architecture-first AI workflow** for building SaaS applications with AI agents (Claude Code, OpenCode, OpenClaude, Hermes, Cursor, Windsurf, etc.).

## Universal Agent Compatibility

This skill works with **any AI agent** that can:
- Read markdown files from the project directory
- Accept prompts like "Read `.ai_engineer/*.md` then implement..."
- Execute shell commands (`prisma generate`, `gh issue create`, etc.)

| Agent | Installation |
|-------|--------------|
| **Claude Code** | Copy to `.claude/skills/ai-engineering-universal/` |
| **OpenCode** | Copy to `.opencode/skills/ai-engineering-universal/` |
| **OpenClaude** | Copy to `.openclaude/skills/ai-engineering-universal/` |
| **Hermes** | `skill_manage install ai-engineering-universal-skill` or copy to `~/.hermes/skills/` |
| **Cursor** | Copy to `.cursor/skills/ai-engineering-universal/` |
| **Windsurf** | Copy to `.windsurf/skills/ai-engineering-universal/` |
| **Any Agent** | Copy skill folder to your agent's skill directory |

---

## Universal Commands (Work in Any Agent)

| Command | Description |
|---------|-------------|
| `ai-eng-init` | Scaffold the 6-file SPEC methodology in `.ai_engineer/` |
| `ai-eng-phase <1-6>` | Show phase details + checklist |
| `ai-eng-stack` | Print the production tech stack with versions |
| `ai-eng-tasks` | Generate GitHub issues from TASKS.md template |
| `ai-eng-context` | Copy all 6 context files to AI agent context window |

> **Note:** In Hermes, prefix with `/` (e.g., `/ai-eng-init`). In other agents, use as prompts or aliases.

---

## The 6-File SPEC Methodology (`.ai_engineer/`)

Create these 6 files **before** writing any code. They become the shared context for **ALL AI agents** (Claude Code, OpenCode, OpenClaude, Hermes, Cursor, Windsurf, etc.).

```
.ai_engineer/
├── SPEC.md            # Product spec: what, who, success metrics, non-goals
├── ARCHITECTURE.md    # System design: components, data flow, folder structure, security boundaries
├── DATA_MODEL.md      # Prisma schema → end-to-end TypeScript types
├── API_CONTRACT.md    # tRPC/REST endpoints, Zod schemas, error codes
├── UI_SPEC.md         # Design tokens, primitive components (Radix), layout, a11y
└── TASKS.md           # Phase-based task breakdown, DoD, GitHub issue templates
```

### `ai-eng-init` — Scaffold All 6 Files

```bash
# Run in project root
mkdir -p .ai_engineer
# Then paste templates below into each file
```

**SPEC.md Template**
```markdown
# SPEC.md

## Project Overview
- **Name:** [Project Name]
- **One-liner:** [What it does in 1 sentence]
- **Target Users:** [Primary personas]
- **Problem:** [Pain point being solved]

## Core Features (MVP)
1. [Feature 1] — [User story]
2. [Feature 2] — [User story]
3. [Feature 3] — [User story]

## Success Metrics
- [Metric 1]: [Target]
- [Metric 2]: [Target]

## Non-Goals (Out of Scope)
- [What you explicitly WON'T build]

## Tech Stack Decisions
- Framework: Next.js 15 (App Router)
- Database: PostgreSQL + Prisma ORM
- Auth: Clerk
- Real-time: Liveblocks + Y.js
- Background Jobs: Trigger.dev
- Deployment: Vercel
- AI Review: CodeRabbit
```

**ARCHITECTURE.md Template**
```markdown
# ARCHITECTURE.md

## System Context Diagram
[Mermaid diagram or description of external systems]

## Component Architecture
- **Frontend:** Next.js App Router (Server Components by default)
- **API Layer:** tRPC v11 / Next.js Route Handlers
- **Database:** Prisma ORM → PostgreSQL (Neon/Supabase)
- **Auth:** Clerk (JWT + Webhooks)
- **Real-time:** Liveblocks + Y.js (CRDT)
- **Background Jobs:** Trigger.dev
- **Observability:** Vercel Analytics + Trigger.dev Dashboard

## Data Flow
1. User Action → Server Component → Server Action / tRPC
2. Mutation → Prisma → PostgreSQL
3. Revalidation → UI Update
4. Real-time → Liveblocks → Other Clients

## Folder Structure
src/
├── app/                    # Next.js App Router
│   ├── (auth)/            # Auth group routes
│   ├── (dashboard)/       # Protected routes
│   └── api/               # Route Handlers
├── components/
│   ├── ui/                # Primitive components (Radix)
│   ├── forms/             # Form components
│   └── features/          # Feature-specific components
├── lib/
│   ├── auth.ts            # Clerk helpers
│   ├── db.ts              # Prisma client (singleton)
│   ├── trpc/              # tRPC setup + routers
│   └── utils.ts
├── hooks/                 # Custom React hooks
└── types/                 # Shared TypeScript types

## Security Boundaries
- Server Components = trusted
- Client Components = untrusted input
- Middleware = auth gate
- API = Zod validation on every endpoint
```

**DATA_MODEL.md Template**
```markdown
# DATA_MODEL.md

## Prisma Schema (schema.prisma)

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole { ADMIN MEMBER VIEWER }
enum ProjectStatus { ACTIVE ARCHIVED DELETED }

model User {
  id            String    @id @default(cuid())
  clerkId       String    @unique
  email         String    @unique
  name          String?
  avatarUrl     String?
  role          UserRole  @default(MEMBER)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  projects      ProjectMember[]
  ownedProjects Project[]  @relation("ProjectOwner")
  activities    Activity[]

  @@index([clerkId])
  @@map("users")
}

model Project {
  id          String   @id @default(cuid())
  name        String
  description String?
  status      ProjectStatus @default(ACTIVE)
  ownerId     String
  owner       User     @relation("ProjectOwner", fields: [ownerId], references: [id])
  members     ProjectMember[]
  canvas      Canvas?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([ownerId])
  @@map("projects")
}

model ProjectMember {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  projectId String
  project   Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  role      UserRole @default(MEMBER)
  joinedAt  DateTime @default(now())

  @@unique([userId, projectId])
  @@map("project_members")
}

model Canvas {
  id        String   @id @default(cuid())
  projectId String   @unique
  project   Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  data      Json     // Y.js doc state
  updatedAt DateTime @updatedAt

  @@map("canvases")
}

model Activity {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  projectId String?
  action    String
  metadata  Json?
  createdAt DateTime @default(now())

  @@index([userId])
  @@index([projectId])
  @@map("activities")
}
```

**Run after editing:**
```bash
npx prisma generate  # Generates end-to-end TypeScript types
```

**API_CONTRACT.md Template**
```markdown
# API_CONTRACT.md

## tRPC Router Structure (src/lib/trpc/routers/)

### projectRouter
```typescript
export const projectRouter = createTRPCRouter({
  // Queries
  list: protectedProcedure
    .input(z.object({ cursor: z.string().optional(), limit: z.number().default(10) }))
    .query(async ({ ctx, input }) => { ... }),

  getById: protectedProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ ctx, input }) => { ... }),

  getCanvas: protectedProcedure
    .input(z.object({ projectId: z.string() }))
    .query(async ({ ctx, input }) => { ... }),

  // Mutations
  create: protectedProcedure
    .input(z.object({ name: z.string().min(1).max(100), description: z.string().optional() }))
    .mutation(async ({ ctx, input }) => { ... }),

  update: protectedProcedure
    .input(z.object({ id: z.string(), name: z.string().optional(), status: z.nativeEnum(ProjectStatus).optional() }))
    .mutation(async ({ ctx, input }) => { ... }),

  delete: protectedProcedure
    .input(z.object({ id: z.string() }))
    .mutation(async ({ ctx, input }) => { ... }),

  // Members
  addMember: protectedProcedure
    .input(z.object({ projectId: z.string(), userId: z.string(), role: z.nativeEnum(UserRole) }))
    .mutation(async ({ ctx, input }) => { ... }),

  removeMember: protectedProcedure
    .input(z.object({ projectId: z.string(), userId: z.string() }))
    .mutation(async ({ ctx, input }) => { ... }),

  updateMemberRole: protectedProcedure
    .input(z.object({ projectId: z.string(), userId: z.string(), role: z.nativeEnum(UserRole) }))
    .mutation(async ({ ctx, input }) => { ... }),

  // Canvas (Real-time via Liveblocks)
  updateCanvas: protectedProcedure
    .input(z.object({ projectId: z.string(), data: z.any() }))
    .mutation(async ({ ctx, input }) => { ... }),
})
```

## Error Codes
- `NOT_FOUND` — Resource doesn't exist
- `UNAUTHORIZED` — Not authenticated
- `FORBIDDEN` — No permission
- `VALIDATION_ERROR` — Zod validation failed
- `CONFLICT` — Optimistic lock conflict
- `RATE_LIMITED` — Too many requests

## Shared Zod Schemas (src/lib/validations/)
```typescript
export const createProjectSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().max(500).optional(),
})

export type CreateProjectInput = z.infer<typeof createProjectSchema>
export type Project = Prisma.ProjectGetPayload<{ include: { members: true } }>
```

**UI_SPEC.md Template**
```markdown
# UI_SPEC.md

## Design Tokens
- **Colors:** CSS variables in `src/app/globals.css` (Tailwind v4)
- **Typography:** Inter (sans), JetBrains Mono (mono)
- **Spacing:** 4px base unit, Tailwind spacing scale
- **Radius:** 4px (sm), 8px (md), 12px (lg), 9999px (full)
- **Shadows:** 3 levels (sm, md, lg) using CSS variables

## Primitive Components (Radix UI + CVA)
Located in `src/components/ui/`

| Primitive | Radix Component | Variants |
|-----------|-----------------|----------|
| Button | `Slot` + `Button` | default, destructive, outline, secondary, ghost, link |
| Input | `Input` | default, error |
| Label | `Label` | — |
| Card | `Card`, `CardHeader`, `CardContent`, `CardFooter` | — |
| Dialog | `Dialog`, `DialogTrigger`, `DialogContent` | — |
| Dropdown | `DropdownMenu`, `DropdownMenuTrigger`, `DropdownMenuContent` | — |
| Tooltip | `Tooltip`, `TooltipTrigger`, `TooltipContent` | — |
| Avatar | `Avatar`, `AvatarImage`, `AvatarFallback` | — |
| Separator | `Separator` | — |
| ScrollArea | `ScrollArea` | — |
| Tabs | `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent` | — |

### CVA Pattern Example
```typescript
// src/components/ui/button.tsx
import { cva, type VariantProps } from "class-variance-authority"

export const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: { variant: "default", size: "default" },
  }
)
```

## Layout System
- **Container:** `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- **Sidebar:** `w-64` (collapsed: `w-16`)
- **Header:** `h-16` fixed
- **Content:** `flex-1 overflow-auto p-6`

## Accessibility (a11y)
- Semantic HTML landmarks (`<main>`, `<nav>`, `<aside>`)
- Focus visible outlines (Tailwind `focus-visible:ring-2`)
- ARIA labels on icon buttons
- Color contrast: WCAG AA minimum
- Reduced motion: `@media (prefers-reduced-motion: reduce)`

**TASKS.md Template**
```markdown
# TASKS.md

## Phase 1: Project Setup & Toolchain (0:03:15 – 0:14:30)
- [ ] Initialize Next.js 15 with TypeScript, Tailwind v4, ESLint
- [ ] Configure Prisma + PostgreSQL (Neon/Supabase)
- [ ] Set up tRPC v11 with protected procedures
- [ ] Configure Clerk authentication
- [ ] Set up GitHub Actions CI/CD
- [ ] Configure CodeRabbit for PR reviews
- [ ] Set up Vercel deployment

## Phase 2: Context Prep — 6-File Methodology (0:14:31 – 0:39:50)
- [ ] Create all 6 SPEC files in `.ai-engineering/`
- [ ] Define product spec (SPEC.md)
- [ ] Design system architecture (ARCHITECTURE.md)
- [ ] Define data models (DATA_MODEL.md)
- [ ] Define API contracts (API_CONTRACT.md)
- [ ] Define UI specifications (UI_SPEC.md)
- [ ] Break down tasks (TASKS.md)
- [ ] Run `npx prisma generate`

## Phase 3: UI Primitives + Layout (0:39:51 – 0:58:16)
- [ ] Build Radix + CVA primitive components
- [ ] Implement design tokens (CSS variables)
- [ ] Create layout components (Sidebar, Header, Container)
- [ ] Implement dark mode with `next-themes`
- [ ] Build form primitives (React Hook Form + Zod)

## Phase 4: Auth (Clerk) + Project CRUD (0:58:17 – 1:31:00)
- [ ] Configure Clerk middleware + webhooks
- [ ] Build protected route group `(dashboard)`
- [ ] Implement project CRUD via tRPC
- [ ] Add optimistic UI updates
- [ ] Implement project member management

## Phase 5: Editor — Liveblocks Canvas (1:31:00 – 2:46:18)
- [ ] Set up Liveblocks + Y.js provider
- [ ] Build collaborative canvas component
- [ ] Implement real-time presence (cursors, selections)
- [ ] Add comments/annotations feature
- [ ] Implement auto-save with debouncing

## Phase 6: AI Features + Trigger.dev + Deploy (2:46:19 – 3:50:28)
- [ ] Build AI spec generator (Vercel AI SDK)
- [ ] Build AI architecture generator
- [ ] Set up Trigger.dev background jobs
- [ ] Configure CodeRabbit PR reviews
- [ ] Deploy to Vercel production

---

## GitHub Issue Template (`.github/ISSUE_TEMPLATE/task.yml`)
```yaml
name: Task
description: Create a task from TASKS.md
title: "[Phase X] Task Title"
labels: ["task", "phase-X"]
body:
  - type: markdown
    attributes:
      value: |
        ## Acceptance Criteria
        - [ ] Criterion 1
        - [ ] Criterion 2
  - type: textarea
    id: notes
    attributes:
      label: Implementation Notes
      placeholder: Reference SPEC files, technical details...
```

## Phase Commands
```bash
# Show phase details
```

---

## Production Tech Stack (`ai-eng-stack`)

| Layer | Technology | Version |
|-------|------------|---------|
| Framework | Next.js | 15 (App Router) |
| Language | TypeScript | 5.5+ |
| Styling | Tailwind CSS | v4 |
| UI Primitives | Radix UI + CVA | Latest |
| Forms | React Hook Form + Zod | Latest |
| Database | PostgreSQL | 16+ (Neon/Supabase) |
| ORM | Prisma | Latest |
| Auth | Clerk | Latest |
| API | tRPC | v11 |
| Real-time | Liveblocks + Y.js | Latest |
| Background Jobs | Trigger.dev | Latest |
| AI SDK | Vercel AI SDK | Latest |
| Deployment | Vercel | — |
| Code Review | CodeRabbit | — |
| Testing | Vitest + Playwright | Latest |
| CI/CD | GitHub Actions | — |

---

## 6 Phases (from Video)

| Phase | Title | Timestamp | Deliverable |
|-------|-------|-----------|-------------|
| 1 | Project Setup & Toolchain | 0:03:15 – 0:14:30 | Next.js, TS, Tailwind, ESLint, Prisma, tRPC, CI/CD |
| 2 | Context Prep — 6-File Methodology | 0:14:31 – 0:39:50 | All 6 SPEC files → `.hermes/` |
| 3 | UI Primitives + Layout | 0:39:51 – 0:58:16 | Radix+CVA component library, dark mode |
| 4 | Auth (Clerk) + Project CRUD | 0:58:17 – 1:31:00 | Full-stack auth, orgs, tRPC CRUD, optimistic UI |
| 5 | Editor: Liveblocks Canvas | 1:31:00 – 2:46:18 | Multiplayer canvas, Y.js, presence, comments, auto-save |
| 6 | AI Features + Trigger.dev + Deploy | 2:46:19 – 3:50:28 | AI architecture/spec generators, background jobs, CodeRabbit, Vercel |

---

## Pro Tips (from Video)

1. **AI as Architecture Partner** — Don't ask AI to code first. Feed it the 6 SPEC files, then ask for implementation.
2. **Live Context** — Keep `.hermes/` in sync. Schema change → update `DATA_MODEL.md` → `npx prisma generate` → types propagate everywhere.
3. **GitHub Issues from TASKS.md** — `gh issue create` for each checkbox → trackable, assignable, reviewable.
4. **CodeRabbit = Junior Reviewer** — Catches security, perf, bugs, type errors. You review architecture.
5. **Trigger.dev > Cron** — Retries, throttling, scheduling, versioning built-in. No serverless timeouts.
6. **Liveblocks + Y.js** — Conflict-free real-time. Don't rebuild Socket.io unless massive scale.

---

## License

MIT — Free to use, modify, distribute.

## Credits

- **JavaScript Mastery** — Original video & methodology
- **Community** — All the open-source tools that make this stack possible
