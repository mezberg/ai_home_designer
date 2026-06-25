# AI Home Designer PRD

## Product
A mobile-first PWA for quick home design ideas.

Core flow: upload a room photo, choose a room type and style, generate a simple AI design plan, save the result, and revisit previous designs.

## MVP Scope
- Email sign up and login with Supabase.
- Private image upload to Supabase Storage.
- Generate one structured design plan from a room photo via OpenRouter.
- Save generated plans to Supabase/Postgres.
- Mobile-first dashboard showing saved designs.
- PWA metadata and installability for Android/iOS.

## Not MVP
- Complex 3D editing.
- Marketplace/shopping automation.
- Collaboration.
- Email campaigns.
- Admin dashboards.

## Success Criteria
- A user can complete the full flow on mobile in under two minutes.
- Generated output is practical, concise, and visually easy to scan.
- Free usage is protected from runaway OpenRouter spend.
