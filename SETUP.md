# Setup guide

## 1. Prerequisites

Install desktop Visual Studio Code and Git. On Ubuntu, for Neon SQL testing:

```bash
sudo apt update
sudo apt install -y git postgresql-client ca-certificates
code --version
git --version
psql --version
```

On macOS or Windows, install Git and PostgreSQL command-line tools using your preferred package manager or PostgreSQL installer. Ensure `psql` is on the VS Code process PATH and a trusted CA root is configured for libpq `verify-full` mode. Restart VS Code after changing PATH.

## 2. Install the extension

```bash
cd ~/Downloads
code --install-extension shah-fazle-elahi-workspace-1.2.0.vsix --force
code --list-extensions --show-versions | grep -i shahfazleelahi
```

Or use the VS Code Command Palette: **Extensions: Install from VSIX...**. Version 1.2.0 updates v1.1.0 using the same extension ID; uninstalling is not necessary. If another welcome-page extension opens at startup, disable it in Extensions. Run **Developer: Reload Window** and click the SFE Workspace icon.

## 3. Project folders

Open **Preferences: Open User Settings (JSON)** and merge the settings in README.md with your existing settings. You can also add a root using the sidebar settings. For example, `~/Projects` containing `~/Projects/storefront/package.json` is detected; a nested project two levels down is not. Add its parent as another root. No hardcoded personal username or machine path is required. On Windows use paths like `C:/Users/YourName/Projects`.

## 4. Configure GitHub

1. Go to https://github.com/settings/personal-access-tokens/new.
2. Create a fine-grained token; give it a descriptive name and an expiry. Select your own account or an authorized organization and only the repositories you want monitored.
3. Grant repository **Contents: Read-only** (Metadata is normally implicit). No write permissions are needed. Organization policy may require approval.
4. In VS Code, run **SFE Workspace: Configure API Credentials**, select `github`, paste the token in the masked field, then refresh. Without a token, public repositories are subject to anonymous API limits.
5. `HTTP 403` can mean rate limit, organization policy, or lack of permission; `HTTP 401` generally suggests invalid authentication. Check token access and expiry.

## 5. Configure Vercel

1. Visit https://vercel.com/account/tokens. Create a token restricted to the appropriate scope and expiry where possible. Vercel tokens may have more privileges than this extension needs; the extension uses GET requests only.
2. Save it with the same VS Code command, choosing `vercel`.
3. Refresh. Projects with local links or a unique exact GitHub repository match are discovered automatically in accessible scopes.
4. If a project lives in another team, add its `team_...` ID in `sfeWorkspace.vercelTeamIds`. Existing `.vercel/project.json` can supply the team ID too. If necessary use card `...` → **Link Vercel project** to select a catalog project or enter the project/team IDs manually.
5. A READY latest production deployment does not guarantee website uptime. Hover over the row for active deployment state and timestamp. Open Live only when an active URL is available.

## 6. Configure Neon API

1. Open https://console.neon.tech/ and create an API key in account or organization settings with appropriate access. Some keys have broader capabilities than required here; keep the key secret.
2. Save it via **SFE Workspace: Configure API Credentials** → `neon`.
3. Add any needed organization IDs to `sfeWorkspace.neonOrganizationIds`, then refresh.
4. Mapping order: manual selection; `NEON_PROJECT_ID` in a local env file; exact Neon endpoint label match (pooled and direct); name suggestion. A name suggestion does not become a link until you select it via card `...` → **Link Neon project**. For redacted URLs, manually confirm the mapping against the Neon console.
5. Compute `idle` is normal for a suspended database. API-linked status is not SQL Connected.

## 7. SQL connection tests without editing .env.local

The extension reads `.env`, `.env.production`, `.env.local`, `.env.production.local` in that order (later values override earlier). It tries supported keys in order: `DATABASE_URL`, `POSTGRES_URL`, `POSTGRES_PRISMA_URL`, `DATABASE_URL_UNPOOLED`, `POSTGRES_URL_NON_POOLING`, `DIRECT_URL`. Invalid values are skipped when another valid Neon URL exists. Values such as redacted Vercel secrets are not valid PostgreSQL URLs.

If no valid URL exists:

1. In Neon console, select the correct project, branch, database and role, then use Connect to copy the connection URL. Use a least-privilege database role when available.
2. In your project card, click `...` → **Set Neon SQL credentials** → **Save connection URL**. Paste into the masked field. This stores the URL in VS Code SecretStorage and does not alter `.env.local`, production deployments, or database data.
3. Refresh and click `...` → **Test Neon connection**. Confirm the prompt. Only a successful read-only `SELECT 1` shows Connected. A test can wake compute and incur usage.
4. Use **SFE Workspace: Test All Neon Databases** or the button in the Neon databases view to test all configured projects, with confirmation and limited concurrency.
5. Remove a saved URL through the same card menu. Provider token clearing does not remove per-project SQL URLs.

Troubleshooting:

| Status | What to do |
| --- | --- |
| Invalid or redacted URL | Save a valid Neon connection URL privately |
| Install psql to test | Install client and restart VS Code |
| Authentication failed | Verify database role and credentials in Neon |
| TLS verification failed | Configure trusted CA certificates; do not disable TLS verification |
| DNS resolution failed | Check the Neon endpoint and network DNS |
| Connection timeout | Check network access, port and Neon status |
| API linked but not connected | Run SQL test; API access alone does not verify SQL |
| Multiple matches | Confirm the correct project using manual mapping |

Do not paste provider keys, SQL URLs, passwords or private `.env` contents into issue reports or chat. The extension does not need a database or cloud deployment of its own.

## 8. Local development and tests

Install Node.js 22+ and npm. Open the extracted source folder, run `npm run check` and `npm test`, then press F5 to launch the development host. `npm run package` invokes official VSCE and writes the named VSIX. See RELEASE.md for GitHub upload and release steps.
