# Plan: AI Home Designer — Production Micro-SaaS

## Context

The public repo `mezberg/ai_home_designer` is a hackathon-grade prototype: no auth, no DB, no payments, stateless PDF-based sessions, Python backend. The goal is to rebuild this as a clean, production-ready micro-SaaS using the same stack conventions as `howtoclosecompany` — Next.js + Supabase + Prisma + Stripe + Vercel — with the AI layer simplified to use Claude's vision API directly (no Python microservice, no CopilotKit complexity).

**Core product:** Upload a room photo → AI generates redesign with furniture layout → save/revisit designs → optional shopping links → paid tiers unlock more generations.

---

## Phase 0 — Manual Prerequisites (one-time, human-in-the-loop)

These cannot be scripted and must be done by Alex before any code runs:

### 1. GitHub
- [ ] Create private repo: `github.com/mezberg/ai_home_designer_pro` (or similar)
- [ ] Add SSH key or use existing: `~/.ssh/github_howtoclosecompany` (or create new keypair for this project)
- [ ] Clone locally to `/home/alex/ai_home_designer/`

### 2. Supabase
- [ ] Create new project at supabase.com (free tier OK for dev)
- [ ] Note: Project URL, anon key, service role key
- [ ] Enable **Email Auth** (Settings → Auth → Providers → Email)
- [ ] Create **Storage bucket** named `room-images` (public: false, file size limit 10MB)
- [ ] Note the Postgres connection string (Settings → Database → Connection string → URI mode, use "transaction" pooler for Prisma)

### 3. Stripe
- [ ] Create products in Stripe dashboard:
  - **Pro Monthly** — £9/month (or chosen price) — note price ID
  - **Pro Annual** — £79/year — note price ID
- [ ] Set up webhook endpoint (after Vercel deploy): `https://[domain]/api/stripe/webhook`
  - Events: `checkout.session.completed`, `customer.subscription.deleted`, `customer.subscription.updated`
- [ ] Note: Secret key, webhook signing secret

### 4. Anthropic API
- [ ] Get API key from console.anthropic.com (claude-sonnet-4-6 with vision for image analysis)
- [ ] Note key for `.env.local`

### 5. Resend
- [ ] Create account at resend.com, verify domain (or use default `@resend.dev` for dev)
- [ ] Note API key

### 6. Vercel
- [ ] Import GitHub repo to Vercel
- [ ] Add all env vars (from `.env.example`)
- [ ] Note deployment URL for Stripe webhook setup

---

## Phase 1 — Project Scaffolding

Create `/home/alex/ai_home_designer/` with the same structure as `howtoclosecompany`:

```
ai_home_designer/
├── app/
│   ├── (public)/           # Landing, pricing, login, signup
│   ├── (app)/              # Auth-gated: dashboard, design/:id, account
│   ├── api/
│   │   ├── design/generate/    # POST: accept image + prompt → call Claude → save design
│   │   ├── design/[id]/        # GET: fetch saved design
│   │   ├── stripe/checkout/    # POST: create checkout session
│   │   ├── stripe/webhook/     # POST: handle Stripe events
│   │   └── upload/             # POST: upload image → Supabase Storage
│   ├── auth/               # Supabase auth callback
│   └── layout.tsx
├── components/
│   ├── ui/                 # shadcn/ui components
│   ├── design/             # DesignCanvas, RoomUploader, FurnitureOverlay
│   └── account/
├── lib/
│   ├── prisma.ts
│   ├── supabase/
│   ├── claude.ts           # Anthropic SDK wrapper for design generation
│   ├── storage.ts          # Supabase Storage helpers
│   └── design-generator.ts # Core AI prompt + response parsing
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── supabase/
├── public/
├── .env.example
├── .env.local              # git-ignored secrets
├── package.json
├── CLAUDE.md
└── vercel.json
```

**Init commands (run after manual setup):**
```bash
cd /home/alex/ai_home_designer
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir --import-alias "@/*"
npx shadcn@latest init          # style: base-nova, base color: neutral
npx prisma init
npm install @supabase/supabase-js @supabase/ssr @prisma/client @prisma/adapter-pg pg
npm install @anthropic-ai/sdk stripe resend
```

---

## Phase 2 — Database Schema

**`prisma/schema.prisma`** — 5 models:

```prisma
model User {
  id               String    @id @default(cuid())
  email            String    @unique
  supabaseId       String    @unique   // Supabase auth.users.id
  tier             Tier      @default(FREE)
  stripeCustomerId String?
  createdAt        DateTime  @default(now())
  designs          Design[]
  payments         Payment[]
}

model Design {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id])
  title       String   @default("Untitled Design")
  imageUrl    String   // Supabase Storage URL (original upload)
  roomType    String   // "living room", "bedroom", etc.
  style       String   // "modern", "scandinavian", etc.
  aiResult    Json     // Claude response: layout description, furniture list, tips
  shoppingLinks Json?  // Optional: [{ name, url, price }]
  createdAt   DateTime @default(now())
}

model Payment {
  id              String   @id @default(cuid())
  userId          String
  user            User     @relation(fields: [userId], references: [id])
  stripeSessionId String   @unique
  tier            Tier
  amount          Int      // in pence
  createdAt       DateTime @default(now())
}

enum Tier {
  FREE
  PRO
}
```

Free tier: 3 designs total. Pro: unlimited.

---

## Phase 3 — Core AI Integration

**`lib/claude.ts`** — Claude claude-sonnet-4-6 vision call:

```typescript
// POST image + preferences → structured JSON response
// Prompt: "You are an expert interior designer. Analyze this room photo.
//   Style: {style}. Room type: {roomType}.
//   Return JSON: { summary, furnitureLayout: [{item, placement, reasoning}],
//                  colorPalette, lightingTips, quickWins }"
```

**`app/api/design/generate/route.ts`:**
1. Check auth (Supabase session)
2. Check tier (free users limited to 3 designs)
3. Fetch image from Supabase Storage as base64
4. Call Claude with vision prompt
5. Parse JSON response
6. Save Design record to DB
7. Return design data

**`app/api/upload/route.ts`:**
1. Validate file (image/*, max 10MB)
2. Upload to Supabase Storage: `room-images/{userId}/{uuid}.jpg`
3. Return storage path

---

## Phase 4 — Key Pages

| Route | Description |
|-------|-------------|
| `/` | Landing: hero with before/after, pricing, CTA |
| `/login` `/signup` | Supabase email auth |
| `/dashboard` | Grid of saved designs + "New Design" button |
| `/design/new` | Upload form: image + room type + style selector |
| `/design/[id]` | Design result: AI analysis, furniture list, tips |
| `/pricing` | Free vs Pro comparison |
| `/account` | Subscription status, usage count |

---

## Phase 5 — Agents Directory

Mirror the `howtoclosecompany` agent structure:

**`/home/alex/agents/ai_home_designer/`:**
- `prompts/dev.txt` — Dev agent: implement GitHub issues, PR to `dev` branch
- `prompts/product.txt` — Product agent: manage backlog, run user tests
- `prompts/user-test.txt` — Browse production, write QA report
- `config.json` — `{ "cycle_pause": 30, "max_runs": 10 }`

---

## Phase 6 — Environment Variables

**`.env.example`:**
```
DATABASE_URL=                          # Supabase Postgres (transaction pooler)
NEXT_PUBLIC_APP_URL=http://localhost:3000

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

ANTHROPIC_API_KEY=

STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PRO_MONTHLY_PRICE_ID=
NEXT_PUBLIC_STRIPE_PRO_ANNUAL_PRICE_ID=

RESEND_API_KEY=
```

---

## Phase 7 — Deployment

**`vercel.json`:**
```json
{
  "crons": [{ "path": "/api/cron/usage-reset", "schedule": "0 0 1 * *" }]
}
```

**`CLAUDE.md`** in project root (same philosophy as howtoclosecompany):
- Stack: Next.js 16, React 19, Tailwind 4, Supabase, Prisma, Stripe, Resend, Anthropic Claude
- PRs go to `dev` branch
- Production auto-deploys from `main`
- All text: English, UK spelling
- Optimise for SEO on all public pages

---

## Execution Order (implementation sequence)

1. **Manual setup** (Phase 0) — Alex creates GitHub repo, Supabase, Stripe, Anthropic key
2. **Scaffold** — `create-next-app`, install deps, init Prisma, init shadcn
3. **DB** — Write schema, push to Supabase, generate Prisma client
4. **Auth** — Supabase email auth middleware, login/signup pages, auth callback
5. **Upload** — Supabase Storage upload API + client-side dropzone
6. **AI generation** — Claude vision API integration + design save
7. **Design pages** — Dashboard grid, new design form, design result page
8. **Payments** — Stripe checkout, webhook, tier gating
9. **Landing page** — Hero, features, pricing, social proof
10. **Agents** — Set up agent prompts directory mirroring howtoclosecompany
11. **Deploy** — Vercel import, env vars, Stripe webhook URL

---

## Verification

- [ ] `npm run dev` starts cleanly on localhost:3000
- [ ] Can sign up, log in, log out (Supabase auth)
- [ ] Can upload a room image (lands in Supabase Storage bucket)
- [ ] AI generation returns structured JSON from Claude (check logs)
- [ ] Design is saved and visible on dashboard
- [ ] Free tier blocks generation after 3 designs
- [ ] Stripe checkout redirects correctly; webhook updates tier to PRO
- [ ] Vercel preview deploy works on push to `dev`
- [ ] Vercel production deploys from `main`
