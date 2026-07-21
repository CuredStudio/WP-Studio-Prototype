# WP Studio / Cured Studio

## Project Genesis

This project starts here.

WP Studio / Cured Studio is now a real project artifact. It begins as a documented idea, prototype direction, tool list, security stance, AI behavior rules, and build plan.

The founder has a Steampunk Plague Doctor HTML editor that can be used to edit early HTML mockups. That editor is part of the creative origin and current available tooling, but WP Studio itself is a new product.

## Product One-Liner

WP Studio / Cured Studio is a lightweight AI-powered WordPress staging workbench for webmasters.

It helps users safely inspect, edit, test, and deploy WordPress changes without the overwhelm of VS Code, code-server, Cursor, or a generic IDE.

## Naming Quick Reference

- **Cured** -> Cured Hosting (curedhosting.com)
- **Cured Hosting** -> parent hosting brand
- **Cured Studio** -> the product (studio.curedhosting.com)
- **WP Studio** -> developer-facing name for Cured Studio
- **Site Brain** -> per-site persistent AI project context
- **Safety Vault** -> append-only file archive, nothing ever overwrites anything
- **The archive** -> CuredStudio/WP-Studio-Archive
- **The repo** -> CuredStudio/WP-Studio

Full details: [docs/NAMING.md](docs/NAMING.md)

Live landing page: https://studio.curedhosting.com

## What This Is

WP Studio is:

- WordPress-focused
- staging-first
- AI-assisted
- lightweight
- project-aware
- safe by default
- focused by default
- designed for capable WordPress operators
- built around reviewable changes

Core workflow:

    Ask AI
    -> AI inspects staging
    -> AI proposes a plan
    -> user approves
    -> AI prepares patch
    -> user reviews diff
    -> apply to staging
    -> preview
    -> deploy review
    -> push live
    -> rollback available

## What This Is Not

WP Studio is not:

- VS Code
- code-server
- Cursor
- a generic IDE
- a Monaco editor clone
- phpMyAdmin
- a raw Linux shell in a browser
- an AI chatbot pasted beside a file tree

Important decision:

    Do not use Monaco.
    Use CodeMirror 6.

Reason:

Monaco is too heavy and too close to VS Code. This project exists because VS Code/code-server style tools are too much surface area for focused WordPress site work.

## Core Product Principles

### 1. Focused by default

Show WordPress things first:

- Theme
- Plugins
- Database
- WP-CLI
- Logs
- Deployments
- Safety Vault

Do not show a raw full filesystem by default.

### 2. Site-first, not file-first

The user opens a WordPress site, not a generic coding workspace.

Main mental model:

    Site -> Staging -> Task -> Plan -> Diff -> Preview -> Deploy

### 3. Staging-first

Production is sacred.

All changes happen on staging first.

Production deploy requires explicit approval.

### 4. AI should already know the project

The user should not have to keep reminding the AI:

- this is WordPress
- use staging
- do not edit production
- preserve child themes
- use WP-CLI
- clear Redis/LiteSpeed cache
- show a plan
- show a diff
- explain changes

The system should know this by default through the Site Brain.

### 5. No overwrite anxiety

The user should never wonder:

    Did my work get saved over?

This is solved with the Safety Vault.

## Current Project Decisions

- Project exists: yes
- Project starts here: yes
- Editor choice: CodeMirror 6
- Avoid: Monaco
- Avoid: code-server
- Avoid: VS Code clone
- Default environment: staging
- Production: locked
- Safety Vault: required
- Overwrite behavior: nothing ever overwrites anything
- AI explanations: required
- AI chatter/acknowledgements: configurable
- Low-chatter mode: required
- Security: non-negotiable
- First deliverable: clickable mockup

## Status

WP Studio v0.1 is in early frontend prototype stage.

Related repositories:
- Genesis archive: https://github.com/CuredStudio/WP-Studio-Archive

Not yet included:
- real backend
- real WordPress integration
- real AI integration

Focus:
- Site Brain
- WordPress-aware navigator
- Staging-first workflow
- CodeMirror 6 editor (planned)
- Safety Vault
- Security model
- Quiet-mode AI
- Clean UI
