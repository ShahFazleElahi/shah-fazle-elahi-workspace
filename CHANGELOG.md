# Changelog

## 1.2.0
- Preserve the 1.1.0 VS Code-native dark grid and sidebar; add mapping, credentials and bulk test actions.
- Detect invalid/redacted local Neon URLs and use a valid fallback where available.
- Store optional project-specific SQL URLs in SecretStorage instead of modifying project files.
- Separate management API and SQL connection state; show sanitized connection errors and latency.
- Discover Vercel projects by exact GitHub repository match with explicit scope options; support manual selection.
- Discover Neon projects by endpoint with name suggestions requiring confirmation; support manual selection.
- Add Node unit tests, CI workflow, setup, contribution, security and release documentation.

## 1.1.0
- Responsive project card grid, sidebar, search, sorting and favourites.
- GitHub, Vercel and Neon integration, local Neon SQL checks.

## 1.0.0
- Initial local project launcher and Activity Bar view.
