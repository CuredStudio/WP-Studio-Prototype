# Product Brief

## Name

Working names:

- WP Studio
- Cured Studio
- Cured WP Studio
- WP Mission Control

Best current framing:

    Cured Studio is a lightweight AI-powered WordPress staging workbench for webmasters.

## Core Thesis

Current AI coding tools are powerful but overwhelming or too generic for WordPress site operators.

The problem is not that the user is incapable.

The problem is that tools like VS Code, Cursor, Copilot, and code-server expose too much general-purpose software development surface area when the actual job is usually:

- edit a theme file
- adjust CSS
- inspect a plugin
- run WP-CLI
- check a database option
- fix a fatal error
- review what changed
- push staging to production safely

WP Studio gives the user the power of AI coding assistance inside a calm, focused, WordPress-native environment.

## Emotional Goal

The product should feel:

    lightweight
    alive
    living inside my projects
    safe by default
    focused by default

The user should not have to remind the AI what the site is every session.

## Target User

A capable WordPress webmaster/operator.

They may not be a full-time software engineer, but they understand enough to:

- know what a theme is
- know plugins can break sites
- recognize CSS/PHP changes
- use staging
- care about production safety
- review a diff if explained clearly
- approve WP-CLI commands if presented safely

They do not want the whole IDE screaming at them.

## V1 Features

1. WordPress-aware file navigator
2. CodeMirror editor
3. AI agent panel
4. Plan/approval/diff workflow
5. WP-CLI runner
6. Read-only database browser
7. Staging preview
8. Deploy review
9. Push live with approval
10. Rollback points
11. Safety Vault

## Core Demo Flow

1. Open WP Studio.
2. Site says: example.com - STAGING ACTIVE.
3. Site Brain shows WordPress/PHP/theme/cache context.
4. User asks: Add a subtle last updated date under blog post titles.
5. AI proposes a plan.
6. User approves the plan.
7. Safety Vault pre-risk snapshot is created.
8. AI prepares a patch.
9. User reviews diff.
10. User applies to staging.
11. Preview updates.
12. AI generates deploy review.
13. User approves push live.
14. Rollback point is created.
15. Live site updated.
