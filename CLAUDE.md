# AI Home Designer

This is a mobile-friendly micro SaaS, not a complex platform.

All solutions must be elegant, simple, and easy to maintain. Avoid complex realisations, unnecessary abstractions, and heavy infrastructure.

## Stack
- Next.js App Router + TypeScript
- PWA, mobile-first for Android and iOS
- Tailwind CSS + shadcn/ui
- Supabase for auth, database, and storage
- OpenRouter for AI generation
- Stripe only when paid tiers are implemented
- No Resend/email system unless explicitly requested

## Product
Upload a room photo, choose a style, receive a simple AI-generated home design plan, and save/revisit designs.

## AI
- Use OpenRouter, not a direct provider SDK, unless explicitly changed.
- Budget cap: 5 USD per week.
- Prefer a cheap vision-capable model first. Escalate model quality only when the output is visibly poor.
- Keep prompts short and structured. Return JSON that the app validates before saving.

## Supabase
- Project URL: https://nmwychgemmlafzohokkb.supabase.co
- Use Supabase for auth, Postgres, and private room image storage.
- Do not print or commit secret keys.

## UX Rules
- Mobile UX comes first.
- PWA installability matters for Android and iOS.
- Keep flows short: upload photo -> choose style -> generate -> save.
- Prefer one clear screen over complex dashboards.
- Public copy and UI text use UK English.

## Git
- Remote: git@github.com:mezberg/ai_home_designer.git
- SSH key: ~/.ssh/github_howtoclosecompany
- PRs go to `dev` branch. `main` auto-deploys to Vercel (once configured).

## Engineering Rules
- Read `PLAN.md` before implementation.
- Implement through small GitHub issues.
- Use the simplest solution that satisfies acceptance criteria.
- Do not add dependencies without a clear user-facing reason.
- Do not create broad abstractions before there are repeated patterns.
- Verify with `npm run build` before shipping code changes once the app exists.
