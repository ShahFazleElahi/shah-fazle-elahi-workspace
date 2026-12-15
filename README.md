# Shah Fazle Elahi Workspace

A local-first desktop VS Code extension for discovering development projects and monitoring GitHub commits, Vercel production deployments and Neon PostgreSQL from a single workspace dashboard.

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg) ![Version](https://img.shields.io/badge/version-1.2.0-blue.svg) ![VS Code](https://img.shields.io/badge/VS%20Code-1.90%2B-007ACC.svg)

**Extension ID:** `shahfazleelahi.workspace`

[Installation & setup](SETUP.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · [Maintainer release guide](RELEASE.md)

## What you get

```text
VS Code Activity Bar / SFE Workspace
  ├─ Overview: project and integration counts
  ├─ Projects: grid, search, favourites and recent projects
  ├─ GitHub: branch, commits and repository state
  ├─ Vercel: production deployment status
  └─ Neon: API compute status and opt-in SQL health checks
```

The dashboard discovers your own local folders. It does not ship with any user's credentials, real project data, or cloud database.

## Features

- Native Activity Bar icon, sidebar, responsive project grid and list view, search, stack filters, favourites and recent projects opened through the extension.
- Discover project folders under configurable roots; open a project in a separate VS Code window or start a terminal there.
- Local Git branch, last commit, working-tree changes and cached upstream comparison. Optional GitHub API checks the latest commit on the local branch (default branch if none is known).
- Vercel production deployment status, date and active target link. Match an existing `.vercel/project.json` or an exact GitHub repository in the accessible Vercel catalog; select a project manually when ambiguous.
- Neon management API project and compute state, endpoint-based mapping, unconfirmed name suggestions, and manual mapping.
- Secure, explicitly requested SQL tests using a saved or local Neon URL. Invalid/redacted values are detected rather than reported as generic network errors. Test all configured databases, or one at a time.
- Credentials stay in VS Code SecretStorage; no telemetry or central backend.

## Quick installation

Requirements: VS Code desktop 1.90+, Git for local repository information, internet for API status, and `psql` for SQL connection tests. Linux is the primary target; Windows and macOS should work with suitable Git, psql and CA trust configuration, but are not runtime-verified. The Node.js shipped with VS Code runs the extension; Node.js 22+ and npm are recommended for development.

1. Download the VSIX from the [GitHub Releases page](../../releases) once the maintainer publishes it.
2. Run `code --install-extension shah-fazle-elahi-workspace-1.2.0.vsix --force`, or choose **Extensions: Install from VSIX...** in the Command Palette.
3. Reload the window and click the SFE Workspace Activity Bar icon, then Overview.
4. Configure roots and optional API credentials as explained in [SETUP.md](SETUP.md).

Example user settings (merge with your existing JSON):

```json
{
  "window.restoreWindows": "none",
  "window.openWithoutArgumentsInNewWindow": "on",
  "workbench.startupEditor": "none",
  "sfeWorkspace.roots": ["~/Downloads", "~/Projects"],
  "sfeWorkspace.autoOpen": true,
  "sfeWorkspace.refreshMinutes": 5,
  "sfeWorkspace.vercelTeamIds": [],
  "sfeWorkspace.neonOrganizationIds": []
}
```

The automatic dashboard opens in empty trusted windows. Set `sfeWorkspace.autoOpen` to false to use only the Activity Bar. Discovery scans immediate children of the configured roots and uses project markers; it does not scan every disk folder or read VS Code's global recent history.

## Commands

Use the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`):

- `SFE Workspace: Open Dashboard`
- `SFE Workspace: Configure API Credentials`
- `SFE Workspace: Clear API Credentials` (provider tokens only)
- `SFE Workspace: Test All Neon Databases`
- `Refresh Projects` (also available in the workspace view)

For project-specific mapping or credentials, use the card's `...` menu. For SQL credentials choose **Set Neon SQL credentials**, then Save or Remove. API keys are distinct from SQL passwords.

## Development and packaging

```bash
git clone https://github.com/shahfazleelahi/shah-fazle-elahi-workspace.git
cd shah-fazle-elahi-workspace
npm run check
npm test
code .
```

If you are using a fork or the repository is published under a different owner, adjust the clone URL. There are no runtime npm dependencies or build/transpile step. Press F5 in VS Code to launch an Extension Development Host. Package with `npm run package` (downloads the official VSCE packaging tool from npm; internet needed). Alternatively use a locally installed `vsce package --no-dependencies`.

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md), and [RELEASE.md](RELEASE.md) for publication steps.

## Monitoring semantics and limitations

- API calls are read-only GET requests. Vercel's latest production-target deployment can differ from the currently active production deployment. The UI labels latest status and provides active URL when available. Git ahead/behind uses cached refs; no automatic git fetch or push.
- Vercel catalog searches the default scope, explicitly configured team IDs and locally linked team IDs. Neon searches the default scope plus configured organization IDs. Each scope is capped at 20 pages per refresh; API rate limits or inaccessible scopes can return incomplete catalogs. Neon endpoint listing is performed for accessible projects. Large accounts may need a longer refresh interval.
- No automatic Vercel-Neon integration association is assumed. Neon uses explicit ID, exact endpoint label, or a name suggestion that requires user confirmation. Redacted local URLs do not contain the host needed for endpoint matching.
- API-verified compute state does not prove SQL authentication, and idle is normal. A SQL test verifies the selected URL at a specific time, not necessarily the production URL. SQL test results are session-only and invalidated on detected URL changes. Tests may wake compute and incur usage charges.
- SQL tests are opt-in, execute only `SELECT 1` with `verify-full`, read-only transaction defaults and timeouts. Linux uses the system CA bundle; on Windows/macOS configure libpq's trusted CA root as appropriate. Credentials are passed to psql via its child process environment, never argv or the webview; local privileged processes may still inspect environments.
- Dotenv files are parsed as data, not executed. This is not shell expansion, and framework-specific environment resolution may differ. Only valid Neon PostgreSQL URLs are supported for SQL tests. Saved per-project URLs override local values.
- This is not a general cloud infrastructure monitor, security scanner, or dependency auditor. No live website uptime probes or deployment history view are included.
- Node-based tests cover parsing, mapping, pagination, TLS options, sanitized errors and webview syntax. Live APIs, native VS Code runtime and cross-platform behavior still require manual verification.

## License

MIT © Shah Fazle Elahi. See [LICENSE](LICENSE).

## HTML Setup Guide

[Download HTML Setup Guide](setup.html)
