# Contributing

Bug reports and pull requests are welcome. Include VS Code version, OS, extension version, expected behavior and a minimal reproduction with dummy project data. Do not include tokens, database URLs, proprietary repo paths or secrets.

1. Fork the repository, create a feature branch, and open the source in VS Code.
2. Run `npm run check` and `npm test` (Node.js 22+).
3. Press F5 to test changes in an Extension Development Host. Check both empty-window startup and existing project windows.
4. Use synthetic credentials and mocked API responses in automated tests. Keep requests read-only; ask users before any SQL health check.
5. Open a pull request describing changes, test results and limitations. Include sanitized screenshots for UI changes.

By contributing, you agree that your contribution is licensed under the repository's MIT license.
