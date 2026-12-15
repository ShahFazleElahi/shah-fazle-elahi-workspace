# Publishing the open-source repository

This source archive is prepared for an MIT-licensed public repository. It does not create or publish the repository automatically. The suggested owner/repo URL is `https://github.com/shahfazleelahi/shah-fazle-elahi-workspace`; replace the owner in package.json and README.md if different.

## Before publishing

- Extract the source archive and open the `shah-fazle-elahi-workspace` folder.
- Review the MIT copyright notice and confirm you have permission to license all included material.
- Run `npm run check` and `npm test`.
- Install the VSIX locally, test startup and sidebar, and verify real GitHub/Vercel/Neon status with your own credentials. Exercise manual mappings, redacted URLs, saved credentials, error states, and bulk tests.
- Check the exact staged files before committing. Do not include any user `.env` or credential file.
- The included VSIX is assembled in standard archive format, not produced by official VSCE in the build environment. For public release, run `npm run package` locally to generate a canonical VSCE package and install that package before uploading it.

## Create a GitHub repository from the terminal

Install GitHub CLI (`gh`) using your platform's official package instructions, authenticate, then run from the source folder:

```bash
gh auth login
git init -b main
git add .
git diff --cached --stat
git status --short
# Review staged files before executing these two commands:
git commit -m "Initial open-source release v1.2.0"
gh repo create shah-fazle-elahi-workspace --public --source=. --remote=origin --push
```

If you already created the repository or this directory is already a Git repository, inspect `git remote -v` and push to the intended origin instead. Do not overwrite existing history. Enable GitHub private vulnerability reporting in repository settings if available.

## Publish a downloadable release

After testing the official VSCE output:

```bash
npm run package
code --install-extension shah-fazle-elahi-workspace-1.2.0.vsix --force
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
gh release create v1.2.0 shah-fazle-elahi-workspace-1.2.0.vsix --verify-tag --title "Shah Fazle Elahi Workspace v1.2.0" --notes-file CHANGELOG.md
```

If the tag or release already exists, review it before modifying anything. GitHub's automatic Source code archives include your committed project. VS Code Marketplace publication is separate and requires a publisher account and authorized publisher credentials. GitHub Releases alone is sufficient for free manual VSIX installation.
