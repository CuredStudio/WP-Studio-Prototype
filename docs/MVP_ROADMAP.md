# MVP Roadmap

## Phase 0 - HTML Mockup

Use:

- Plague Doctor editor
- browser
- single HTML file

Goal:

    Make the product visible.

Deliverable:

    prototypes/wp-studio-mockup.html

## Phase 1 - React Prototype

Use:

- Vite
- React
- Tailwind
- fake data

Goal:

    Make the product component-based and clickable.

## Phase 2 - CodeMirror

Add:

    CodeMirror 6

Goal:

    Replace fake code box with real editor.

Support:

- PHP
- CSS
- JavaScript
- HTML
- JSON

## Phase 3 - Fake AI Workflow

Use hardcoded AI responses.

Goal:

    Prove the plan/diff/staging/deploy flow before using real AI.

Simulate:

- Generate Plan
- Approve Plan
- Prepare Diff
- Safety Vault Snapshot
- Apply to Staging
- Deploy Review
- Push Live

## Phase 4 - Site Brain Mock

Use static JSON.

Goal:

    Show persistent project context.

Example:

    site: example.com
    environment: staging
    WordPress: 6.6.x
    PHP: 8.3
    server: LiteSpeed
    cache: Redis
    active theme: cured-child
    production locked: true

## Phase 5 - Backend Prototype

Build services for:

- file reading
- file search
- patches
- diffs
- WP-CLI runner
- database read access
- Safety Vault
- audit log
- deploy simulation

## Phase 6 - Real WordPress Staging

Connect to one safe test WordPress site.

First real commands:

    wp core version
    wp theme list
    wp plugin list
    wp option get siteurl
    wp cache flush

First real file work:

- read active theme files
- generate diff
- create Safety Vault snapshot
- apply small patch to staging

## MVP Definition Of Done

MVP demo succeeds if it can:

1. Open WP Studio.
2. Show example.com in STAGING.
3. Show Site Brain context.
4. Show WordPress navigator.
5. Open single.php.
6. Ask AI for a change.
7. Generate a plan.
8. Approve plan.
9. Show diff.
10. Create fake Safety Vault snapshot.
11. Apply to staging.
12. Show preview.
13. Show deploy review.
14. Push live simulation.
15. Show deploy log.
