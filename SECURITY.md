# Security and privacy

Do not publish secrets, `.env` files, private Vercel metadata, database connection strings or provider tokens. Report suspected vulnerabilities privately through the repository's GitHub private vulnerability reporting feature if enabled. If unavailable, ask the maintainer for a private reporting channel without disclosing sensitive details in public.

The extension uses VS Code SecretStorage for provider tokens and optional SQL URLs. It reads local project metadata and selected dotenv files, calls GitHub/Vercel/Neon read-only APIs, and uses `psql` only after explicit confirmation. No telemetry or centralized backend is included. Project names, repository names, commit details and paths can appear in the dashboard; sanitize screenshots before sharing. API tokens may grant broader access than used by the extension, so restrict scope and expiry.

This is not a formal security audit or production certification. Avoid pointing the extension at untrusted downloaded project directories. Keep VS Code, Git, Node and PostgreSQL client up to date. Rotate credentials immediately if accidentally exposed.
