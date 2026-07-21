# Site Brain

## Concept

The AI should not be a floating chatbot.

It should be a resident assistant attached to each WordPress site.

The Site Brain is persistent project context that loads automatically every time the user opens a site.

## The User Should Not Have To Remind The AI

- this is WordPress
- this is staging
- production is locked
- WP-CLI exists
- PHP version
- LiteSpeed/Redis stack
- active theme
- child theme rules
- installed plugins
- project preferences
- Safety Vault rules
- deploy review rules

## Site Brain Layers

### 1. Global Studio Rules

Apply to every site.

- Never edit production directly.
- All writes happen on staging first.
- Show plan before changes.
- Show diff before apply/deploy.
- Prefer WordPress core functions.
- Follow WordPress coding standards.
- Prefer hooks, filters, and child-theme edits.
- Never edit parent theme unless explicitly approved.
- Never guess plugin APIs. Inspect plugin files first.
- Database is read-only by default.
- Dangerous actions require approval.
- Create Safety Vault snapshots before risky actions.
- Create rollback point before deploy.

### 2. Auto-Detected Site Facts

Example:

    Site: example.com
    Production URL: https://example.com
    Staging URL: https://staging.example.com
    WordPress: 6.6.x
    PHP: 8.3
    Server: LiteSpeed
    Cache: Redis
    Database prefix: wp_
    Multisite: no
    Active theme: cured-child
    Parent theme: cured
    WP-CLI: available
    Production: locked

### 3. Project Preferences

User-editable memory.

Example:

- Keep changes lightweight.
- Avoid installing new plugins unless asked.
- Prefer child theme edits.
- Preserve existing design style.
- Brand color is #16a34a.
- Performance matters more than animations.
- Explain code changes in plain English.

### 4. Current Task Context

Example:

    Add a subtle last updated date under blog post titles.

## Storage Idea

Store outside web root:

    /home/account/.wp-studio/
      site-profile.json
      instructions.md
      agent-policy.json
      file-index.sqlite
      deploy-history.json
      audit-log.jsonl
      safety-vault/
      snapshots/

Do not store Site Brain or Safety Vault in public web paths.
