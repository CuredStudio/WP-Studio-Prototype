# Project Log

## Genesis Archive Published

WP Studio / Cured Studio now exists as a remote GitHub archive.

Repository:
https://github.com/CuredStudio/WP-Studio-Archive

Founding decisions:
- WP Studio is a lightweight AI-powered WordPress staging workbench.
- Not VS Code, not code-server, not a generic IDE.
- Use CodeMirror 6, not Monaco.
- Production is sacred.
- Staging-first for all changes.
- AI must be project-aware through Site Brain.
- Safety Vault is append-only.
- Nothing ever overwrites anything.
- AI acknowledgement/chatter must be configurable.
- Security is non-negotiable.

## Subdomain and Naming Established

Cured Studio now has:
- A public home at https://studio.curedhosting.com
- A canonical naming guide at docs/NAMING.md
- A README naming quick reference
- Naming awareness added to docs/AI_SYSTEM_PROMPT.md

Interpretation rule:
- "cured" refers to Cured Hosting (curedhosting.com) unless clearly stated otherwise.
- "cured studio" and "wp studio" refer to this product.

## Landing Page Deployed

- URL: https://studio.curedhosting.com
- Source: public/studio-landing/index.html
- Deployed build: dist/studio-landing/
- Added:
  - robots.txt
  - sitemap.xml
  - .htaccess (HTTPS redirect, caching, security headers)
- Buttons verified:
  - GitHub -> https://github.com/CuredStudio
  - Cured Hosting -> https://curedhosting.com
