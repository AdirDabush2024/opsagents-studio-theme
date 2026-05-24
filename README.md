# OpsAgents Studio — Shopify Theme

**Canonical Studio theme repo.** Powers https://studio.opsagents.agency on Shopify dev store `u5rtvy-0a.myshopify.com`.

## Deploy

Every commit to `main` auto-pushes to the **LIVE** theme via `.github/workflows/shopify-theme-deploy.yml`. There is no staging environment between merge and prod — preview locally first.

## Dev workflow

```bash
git clone git@github.com:OpsAgentsAI/opsagents-studio-theme.git
cd opsagents-studio-theme
shopify theme push --development               # ephemeral preview URL
# or
shopify theme push --unpublished --theme=<your-name>-preview   # persistent slot
```

**Watch-out:** `shopify theme push --json` reports `exit=0` even when Shopify silently rolls back due to schema errors. Always grep `--json` output for `"errors"` after every push.

## Archived predecessors (do not use)

These repos were superseded by this one. They are read-only:

- `OpsAgentsAI/opsagents-studio-theme-v2`
- `OpsAgentsAI/shopify-opsagents-studio`
- `OpsAgentsAI/opsagents-studio-theme-patches`

## Related repos

| Repo | Purpose |
|---|---|
| `OpsAgentsAI/opsagents-studio` | Ops scripts / session scratchpad (FLUX deploy, Vertex bridge) |
| `OpsAgentsAI/opsagents-studio-backend` | Cloud Run service for Shopify order webhooks + order list API |

## Cards / boards

- Sprint board: https://trello.com/b/uYI69cff/opsagents-studio
- Onboarding brief: https://trello.com/c/02sXYLLz
