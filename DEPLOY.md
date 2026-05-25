# Studio Theme Deploy

This repo uses two GitHub Actions workflows:

- **`shopify-theme-deploy.yml`** — auto-deploys to the LIVE theme on every push to `main`.
- **`shopify-theme-staging.yml`** — pushes every PR (and any branch on dispatch) to a persistent unpublished **Staging** theme on the same store, so reviewers can preview the change before it goes live.

Both deploy to the same Shopify store (`u5rtvy-0a.myshopify.com`).

## Live deploy (already wired)

### Setup (one-time, already done)

1. **Install the Theme Access app on the u5rtvy-0a store:**
   - Go to https://apps.shopify.com/theme-access
   - Install the app on u5rtvy-0a.myshopify.com
   - From the store admin, generate a Theme Access password

2. **Add the secret to this repo:**
   - Go to https://github.com/OpsAgentsAI/opsagents-studio-theme/settings/secrets/actions
   - Create a new repository secret:
     - Name: `SHOPIFY_CLI_THEME_TOKEN`
     - Value: Paste the Theme Access password (starts with `shpat_`)
   - **IMPORTANT:** Never commit this password. Store it ONLY as a GitHub Actions secret.

### Usage

After setup, every push to `main` that touches the theme directories automatically deploys to LIVE on `https://studio.opsagents.agency`. No manual steps needed.

**Manual deploy (if needed):**
```bash
shopify theme push --path . --store u5rtvy-0a.myshopify.com --live --allow-live
```

## Staging deploy (new — operator one-time setup required)

### Why

Previously every push to `main` went straight to LIVE — no preview surface. Adir's footer + pricing CTA fixes on 2026-05-25 are the canonical example: the Trello "Deploy Staging" column was misnamed because there was no staging.

The staging workflow fixes this:

- Open a PR → CI pushes the PR head to a persistent **Staging (auto)** theme on the store and comments the preview URL on the PR.
- Each new PR commit replaces the staging theme contents (concurrency cancels older runs — last commit wins).
- Merge to `main` → the live workflow takes over and publishes.

### Setup (one-time operator step)

This must be done by Michal (or anyone with Shopify Admin access to `u5rtvy-0a.myshopify.com`):

1. **Create the staging theme on the store.**

   Easiest path — Shopify Admin UI:
   - Open https://admin.shopify.com/store/u5rtvy-0a/themes
   - Scroll to the **Theme library**, click **Add theme** → **Upload zip file**
   - Either upload a current theme zip (download from the live theme's `Actions → Download theme file` and re-upload it), or duplicate the live theme via **Actions → Duplicate**
   - Rename the new theme to `Staging (auto)` so it's obvious in the editor
   - The theme will be **unpublished** (the LIVE theme stays live).

   Alternative — Shopify CLI from your Mac:
   ```bash
   cd ~/path/to/opsagents-studio-theme
   shopify theme push --path . --unpublished --store u5rtvy-0a.myshopify.com
   # Then rename the new theme in Admin → Themes → Actions → Rename to "Staging (auto)"
   ```

2. **Grab the theme ID.**
   - In the Admin, click **Customize** on the new "Staging (auto)" theme.
   - The URL bar now reads `...themes/<THEME_ID>/editor` — that's the ID.
   - Or via CLI: `shopify theme list --store u5rtvy-0a.myshopify.com` and copy the ID for `Staging (auto)`.

3. **Add the secret to this repo:**
   - Go to https://github.com/OpsAgentsAI/opsagents-studio-theme/settings/secrets/actions
   - New repository secret:
     - Name: `SHOPIFY_THEME_ID_STAGING`
     - Value: the numeric theme ID from step 2
   - The `SHOPIFY_CLI_THEME_TOKEN` secret from the live deploy is reused — no second token needed.

4. **Verify:**
   - Push any change on a feature branch and open a PR.
   - The **`Deploy Studio theme (staging)`** workflow should run; on success it comments a preview URL on the PR.
   - Open the preview URL in a browser — the staging theme should render the PR's changes.

### Preview URL pattern

```
https://u5rtvy-0a.myshopify.com/?preview_theme_id=<SHOPIFY_THEME_ID_STAGING>
```

The PR comment renders this URL fully resolved.

### What the staging workflow does NOT do

- It does not publish the staging theme to live. Only `shopify-theme-deploy.yml` does that, and only on push to `main`.
- It does not create a new theme per PR. One persistent `Staging (auto)` theme is shared — the most recent PR push to that theme wins. If you want per-PR isolation, switch the workflow's `--theme <id>` to `--unpublished --name "pr-${{ github.event.pull_request.number }}"` and manage cleanup separately.

## Token distinction

- **Theme Access password** (`shpat_*`) — Used by both workflows via `SHOPIFY_CLI_THEME_TOKEN`. Generate from apps.shopify.com/theme-access.
- **Admin API access token** — Do NOT use this for theme deploys. Admin tokens are for the Shopify Admin API, not theme deployment.
- **`SHOPIFY_THEME_ID_STAGING`** — A numeric ID, not a secret in the cryptographic sense; stored as a GHA secret only for clean injection into the workflow env.
