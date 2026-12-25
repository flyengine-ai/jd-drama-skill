# Changelog

## 1.0.0-beta.17

- Match the Skill bundled in CLI 1.0.0-beta.17 and pair with MCP 0.1.0-beta.12.
- Add marketing conversations, direct image and video generation, site skills, presenter videos and product launches.
- Add blank short dramas and manual asset entry for verified free-create projects. Script projects still require system extraction and parsing.
- Preview actual per-shot references, sound, draft settings and prices. Bind submission to the approved quote and check the original request after a timeout.
- Require the matching backend. Older unquoted segment submissions are not a fallback.

## 1.0.0-beta.12

- Match the Skill bundled in CLI 1.0.0-beta.12 and pair with MCP 0.1.0-beta.9.
- Add role voice binding, episode audio uploads and references, and adaptation version renaming.
- Add external posting, cover extraction, publication status and analytics. Require separate permissions and an exact preview before posting.
- Keep legacy channels immediate-only. A schedule must never be downgraded to an immediate submission.

## 1.0.0-beta.11

- Require CLI 1.0.0-beta.11; pair with MCP 0.1.0-beta.8.
- Add explicit deletion scope and episode-scoped conversation discovery and continuation.
- Include draft promotion, audio replacement, persona library, adaptation checks and own subscription entitlements.

## 1.0.0-beta.10 - 2026-10-30

- Require JianDan CLI `1.0.0-beta.10`; pair with MCP `0.1.0-beta.7`.
- Synchronize `SKILL.md` with the CLI-bundled Skill.
- Add optional-permission workflows for personas, model discovery, credits and general image/video tasks.
- Add video remake: upload for a quote, user-confirmed copyright and credit cap before paid parsing, automatic project creation and retry.
- Add the remake adaptation assistant: plan-only chat, quoted execution, pipeline resume, version switching and per-segment original references.
- Add episode cut versions: list, upload an offline edit as the published version, archive or restore.
- New commands need the matching backend deployment; a 404 means the server does not offer them yet.

## 1.0.0-beta.9 - 2026-09-23

- Require JianDan CLI `1.0.0-beta.9`; pair with MCP `0.1.0-beta.6`.
- Synchronize `SKILL.md` with the CLI-bundled Skill.
- Document canonical project aspect-ratio codes: `portrait_9_16` and `landscape_16_9`.
- Explain known-label normalization, enabled-code discovery for other formats, and the limits of local dry-run validation.
- Add explicit vertical framing to the English and Chinese project-creation examples.
- Preserve browser authorization, shared-session safeguards, and mandatory system asset parsing.

## 1.0.0-beta.8 - 2026-09-23

- Require JianDan CLI `1.0.0-beta.8`; pair with MCP `0.1.0-beta.5`.
- Document non-blocking browser authorization for WorkBuddy and other connector runtimes.
- Complete pending authorization through status, doctor, or release-check after browser approval; respect polling intervals and avoid duplicate logins.
- Explain config/API isolation and shared locking for concurrent authorization checks.
- Preserve the system asset parsing workflow and shared local session guidance.

## 1.0.0-beta.6 - 2026-09-17

- Require JianDan CLI `1.0.0-beta.6`; pair with MCP `0.1.0-beta.4`.
- Coordinate shared local authorization across agents and concurrent CLI processes; avoid automatic logout/login repairs.
- Require system asset extraction and deep parsing for every script source; remove manual asset creation from agent workflows.
- Preserve edits and image regeneration for existing parsed assets.
- Clarify that older-client enforcement requires the matching backend deployment; client publication does not deploy the backend.

## 1.0.0-beta.5 - 2026-09-11

- Require JianDan CLI `1.0.0-beta.5` and document reauthorization for expanded brand/material scopes.
- Add script episode replacement, AI verification, version history, and restore workflows.
- Add material-library reads and writes, brand profile management, and manual role/scene creation.
- Document the uploaded-script two-stage asset extraction and parsing workflow.
- Add Seedance 2.5 storyboard generation settings and explicit video-model unlock guidance.
- Add local video attachment and WorkBuddy harness handoff instructions.

## 1.0.0-beta.3 - 2026-08-25

- Publish the first standalone JianDan Agent Skill repository.
- Use browser-based JianDan account authorization only.
- Default to the JianDan production API.
- Support Codex, OpenClaw, and TRAE skill installation paths.
- Add brand association during initial project creation.
- Add uploaded-script asset parsing, storyboard editing, video workflows, and task diagnostics.
- Keep all live writes behind `--confirm` after a matching `--dry-run` preview.
