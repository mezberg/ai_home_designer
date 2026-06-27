# AI Home Designer — Project Setup

## Status

| Item | Status |
|------|--------|
| `CLAUDE.md` — Git section added | Done |
| `config.json` — fixed to valid JSON | Done |
| `scripts/run_user_test.sh` — added Claude fallback | Done |
| `.mcp.json` — Supabase MCP config created | Done |
| `.gitignore` — `.mcp.json` added (keeps PAT out of git) | Done |

---

## Manual Steps Required

### 1. GitHub CLI re-auth

The `gh` token is invalid — agents cannot access issues without it:

```bash
gh auth login -h github.com
```

Choose SSH + existing key (`~/.ssh/github_howtoclosecompany`) when prompted.

### 2. Supabase MCP personal access token

Open `/home/alex/ai_home_designer/.mcp.json` and replace `SUPABASE_PERSONAL_ACCESS_TOKEN` with a real token from:

> app.supabase.com → Account → Access Tokens → Generate new token

This is your **personal** access token — not the project service role key.

Once set, reload the Claude Code session in the `ai_home_designer` directory and the `supabase` MCP tools will be available.

### 3. GitHub issue labels

Once `gh auth` is fixed, create the label set the agents expect:

```bash
for label in "goal" "strategy" "human-blocker" "dev-task" "ready-for-review" "needs-clarification" "P1" "P2" "P3"; do
  gh label create "$label" --repo mezberg/ai_home_designer --force
done
```

---

## Agent Locations

- Prompts: `/home/alex/agents/ai_home_designer/prompts/`
  - `product.txt` — PM agent
  - `dev.txt` — Dev agent
  - `user-test.txt` — User-test agent
- Memory: `/home/alex/agents/ai_home_designer/product/memory.md`
- Config: `/home/alex/agents/ai_home_designer/config.json`
- User-test script: `/home/alex/agents/ai_home_designer/scripts/run_user_test.sh`

## Key References

- Git remote: `git@github.com:mezberg/ai_home_designer.git`
- SSH key: `~/.ssh/github_howtoclosecompany`
- Supabase project: `nmwychgemmlafzohokkb`
- PRs target `dev` branch; `main` → Vercel (not configured yet)
