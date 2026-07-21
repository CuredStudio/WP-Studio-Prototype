# Safety Vault

## Non-Negotiable Invariant

    Nothing ever overwrites anything.

The Safety Vault is an append-only neutral archive.

It automatically copies:

- open files
- unsaved editor buffers
- staged AI changes
- deploy diffs
- pre-risk snapshots

into a neutral folder using timestamped, collision-resistant names.

## Purpose

The user should never wonder:

    Did my work get saved over?

## Rules

The Safety Vault must never:

- rename active files
- overwrite active files
- overwrite existing vault files
- silently replace one backup with another
- restore over staging without approval
- restore directly to production

The Safety Vault must always:

- create a new timestamped copy
- use a neutral folder outside web root
- preserve original files unchanged
- write a snapshot manifest
- allow compare/restore later

## Example Vault Path

    /home/account/.wp-studio/safety-vault/example.com/2026-07-20/

## Example Snapshot Files

    staging__wp-content_themes_cured-child_single.php__2026-07-20_23-55-00__01JZ.php
    staging__wp-content_themes_cured-child_style.css__2026-07-20_23-55-00__01JZ.css
    snapshot-manifest.json

## Naming Rule

Use:

    original-path-or-name__YYYY-MM-DD_HH-MM-SS__UNIQUE-ID.ext

A timestamp alone is good, but for the promise "nothing ever overwrites anything", use:

    timestamp + unique ID + exclusive create/no-clobber write

If a collision somehow happens, generate a new name.

## Safety Vault Is Not Save

Safety Vault does not replace normal saving.

It is a black box recorder for project work.

Normal Save:

    Writes the active file.

Safety Vault:

    Copies current work into neutral archive with a new name.

## Restore Rules

Default safe restore actions:

- View
- Compare with current
- Restore as copy
- Download

Risky restore action:

- Replace staging file with this version

Replacing staging requires explicit approval.

Production restore must go through staging and deploy review.
