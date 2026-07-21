# Cured Studio Naming Guide

This document defines the shared vocabulary for the Cured project family.

Any human, AI assistant, contributor, or automation should read this and understand what each term refers to.

## Canonical Names

### Cured
Short reference to the base brand and base domain.
- Refers to: Cured Hosting
- Base domain: curedhosting.com
- When someone says "cured", they mean Cured Hosting unless the context clearly says otherwise.

### Cured Hosting
The parent hosting company and brand.
- Base domain: curedhosting.com
- Business function: managed WordPress hosting
- Owns and operates all other Cured properties.

### Cured Studio
The product being built. A lightweight AI-powered WordPress staging workbench.
- Subdomain: studio.curedhosting.com
- GitHub org: CuredStudio
- Working repo: CuredStudio/WP-Studio
- Genesis archive: CuredStudio/WP-Studio-Archive
- Also referred to as "WP Studio" in developer-facing docs.

### WP Studio
Developer-facing name for Cured Studio.
- Same product as Cured Studio.
- Used inside the codebase, repo names, and technical docs.
- Marketing-facing name is "Cured Studio".

### Site Brain
Persistent per-site project context inside Cured Studio.
- Stored outside the web root.
- Loads automatically when a site is opened.
- Tells the AI: WordPress version, PHP version, active theme, plugins, cache, staging rules, safety rules.

### Safety Vault
Append-only neutral archive of open files, unsaved buffers, staged AI changes, and deploy diffs.
- Rule: nothing ever overwrites anything.
- Rule: active files are never renamed.
- Rule: active files are never overwritten.
- Rule: existing vault files are never overwritten.
- Storage: outside the web root.

## Domain Map

- Base domain:        curedhosting.com
- Product landing:    studio.curedhosting.com
- Docs (future):      docs.curedhosting.com
- Prototypes / lab:   lab.curedhosting.com
- Status (future):    status.curedhosting.com
- Marketing (future): www.curedhosting.com

## Repo Map

- GitHub org:           https://github.com/CuredStudio
- Working repo:         https://github.com/CuredStudio/WP-Studio
- Genesis archive repo: https://github.com/CuredStudio/WP-Studio-Archive

## Person / Owner Handles

- GitHub owner handle:    @PlagueDoctorgeneral
- Personal project brand: Plague Doctor (Plague Doctor Editor, PlagueDr-ProxySuite, etc.)

## Naming Rules for Chats and AI Assistants

1. "cured" without context -> curedhosting.com (the base brand).
2. "cured hosting" -> the company Cured Hosting.
3. "cured studio" -> the product Cured Studio, hosted at studio.curedhosting.com.
4. "wp studio" -> same as Cured Studio (developer-facing name).
5. "the studio" -> Cured Studio.
6. "site brain" -> per-site persistent AI context inside Cured Studio.
7. "safety vault" -> append-only file archive inside Cured Studio.
8. "the archive" -> the Genesis archive repo CuredStudio/WP-Studio-Archive.
9. "the repo" or "the working repo" -> CuredStudio/WP-Studio.
10. "plague doctor" -> founder's personal creative brand and related tools.

## Rule of Precedence

If a term is ambiguous:
1. Try to match it against the Canonical Names section above.
2. If still ambiguous, ask before assuming.
3. Never assume "cured" means anything other than Cured Hosting unless the sentence clearly says otherwise.
