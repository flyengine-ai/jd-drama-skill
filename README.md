# JianDan Short-Drama Skill

Official [JianDan](https://jiandan.flyengine.cn/) Skill for Codex, OpenClaw, TRAE and other compatible agents. Use `jd-drama` to develop a marketing idea, create a standalone image or video, or produce a short drama shot by shot.

[中文说明](./README.zh-CN.md)

## Status

- Skill version: [1.0.0-beta.17](https://github.com/flyengine-ai/jd-drama-skill/releases/tag/v1.0.0-beta.17)
- Required CLI: `@flyengine/jd-drama-cli@1.0.0-beta.17` or later
- Matching MCP: `@flyengine/jd-drama-mcp@0.1.0-beta.12` (optional)
- Service: [jiandan.flyengine.cn](https://jiandan.flyengine.cn/)
- Stage: public beta

The CLI defaults to production and uses real credits. Preview each write with `--dry-run` and obtain approval before using `--confirm`. New commands require a matching backend. If a route is unavailable, stop; do not fall back to unquoted generation or raw API calls.

## Choose a workflow

| Goal | Start here |
| --- | --- |
| Develop a campaign | Use `chat` to discuss a brief, review copy and resume a conversation. A suggested prompt is not a generation order. |
| Make a standalone image or video | Use `image quote` or `video quote`, then preview the matching `create` command with the quote ID. No drama project is needed. |
| Run a JianDan site skill | Use `creative list` and `creative info` to inspect current options. Use `spoken` for presenter videos and `launch` for product launches. |
| Build a short drama | Start with `free-create` for a blank project, `ai-script` for an idea, `imports` for a script, or `remake` for an authorized reference video. |
| Produce an episode | Edit scripts and assets, bind voices, configure Seedance storyboards, inspect references and quote shots. Use `ffprobe` for audio uploads. |
| Deliver and publish | Manage episode cuts separately from external posting. Review the exact account, cut, content and schedule before using `publish`. |

Use `projects`, `brands`, `materials`, `personas`, `models` and `credits` to inspect available resources. Request only the permissions needed for the chosen workflow.

## Install

Install the CLI first:

```bash
npm install -g @flyengine/jd-drama-cli@beta
jd-drama --version
```

Install the bundled skill for your agent:

```bash
# Codex
jd-drama --json skill install --target codex --scope user --dry-run
jd-drama --json skill install --target codex --scope user --confirm

# OpenClaw
jd-drama --json skill install --target openclaw --scope user --dry-run
jd-drama --json skill install --target openclaw --scope user --confirm

# TRAE, run in the target project
jd-drama --json skill install --target trae --scope project --project-dir . --dry-run
jd-drama --json skill install --target trae --scope project --project-dir . --confirm

# WorkBuddy, run in the target project and follow the returned harness sync steps
jd-drama --json skill doctor --target workbuddy
```

For a manual install, use the root [SKILL.md](./SKILL.md) or the [release ZIP](https://github.com/flyengine-ai/jd-drama-skill/releases/download/v1.0.0-beta.17/jd-drama-skill-v1.0.0-beta.17.zip). The ZIP contains a single `jd-drama/` directory and does not include the CLI.

**Upgrading:** Updating the CLI alone does not replace an installed Skill. Run `jd-drama --json skill doctor --target codex` for Codex, or use your agent's target. If files differ, review the installation preview and back up any local edits before adding `--force` to a confirmed install. For WorkBuddy follow the harness instructions instead.

## Authorize

```bash
jd-drama --json doctor
# Only if auth.browserAuthorization.needsLogin is true:
jd-drama auth login
jd-drama --json release-check
```

Authorization happens in the JianDan website. Never provide a JianDan password or manually copied token to an agent.

Connectors that cannot keep a login process running can use non-blocking authorization with the required CLI:

```bash
jd-drama auth login --no-wait --no-open
# After browser approval:
jd-drama --json auth status
jd-drama --json release-check
```

The CLI saves the pending request before showing the verification URL. Status, doctor, and release checks can finish that request after browser approval. While `pendingAuthorization` is true, wait for `retryAfterSeconds` instead of starting another login. Pending requests and saved credentials are isolated by config path and API environment, and concurrent status calls share the credential lock. MCP `0.1.0-beta.6` and later start this non-blocking flow automatically through `jd_drama_auth_login`; call `jd_drama_status` after browser approval.

Local agents normally share one browser authorization. Check `jd-drama --json doctor` and authorize only when `auth.browserAuthorization.needsLogin` is true. Do not log out and log in as an automatic repair: logout revokes the shared session for all tools. Resolve filesystem, Keychain, or network diagnostics before retrying. Missing brand/material scopes require one new browser approval, without a preceding logout.

## Quick Start

```bash
jd-drama --json projects list --limit 10
jd-drama --json brands list --limit 10
jd-drama --json materials folders
jd-drama --json ai-script options
jd-drama --json tasks recovery-plan PROJECT_ID
```

Preview project creation without writing data:

```bash
jd-drama --json ai-script create \
  --idea "A fast-paced urban product marketing short drama" \
  --episode-count 1 \
  --name "Agent beta test" \
  --aspect-ratio-code portrait_9_16 \
  --generate \
  --dry-run
```

### Blank projects and quoted video

A blank project skips script parsing. The first two commands list available options and preview a new project. The video example is a separate preview for an existing shot. Replace the IDs and select a model that supports the requested draft resolution.

```bash
jd-drama --json free-create options
jd-drama --json free-create create --name "Morning Coffee" --aspect-ratio-code 9:16 --dry-run

jd-drama --json video generate PROJECT_ID --episode-id EPISODE_ID \
  --segment-ids SEGMENT_ID --model-code MODEL_CODE --resolution 480p \
  --draft --audio false --dry-run
```

1. Use the project owner's account with `drama:read` and `drama:write`. A signed-in preview returns `data.quote`. For a quote alone, use `video segment-quote` with the same options but no write flag. This is different from standalone `video quote`.
2. Compare `linkedAssets` (episode candidates) with each shot's actual references, image slots and blockers. Fix missing images and unresolved tags. Only use `--allow-text-only` if the user accepts appearance drift. To request silence, keep `--audio false` on both calls and remove conflicting audio references.
3. Review the model, duration, resolution, draft mode, sound, references and total credits. A blocked or offline preview cannot be submitted. After approval replace `--dry-run` with `--confirm --quote-key APPROVED_QUOTE_KEY`, using the exact `data.quote.quoteKey`. This checks for changes rather than reserving credits. Changes require a fresh preview and approval.
4. If submission times out, check each shot with the original key before considering a retry:

```bash
jd-drama --json video segment-status PROJECT_ID --episode-id EPISODE_ID \
  --segment-id SEGMENT_ID --quote-key ORIGINAL_QUOTE_KEY
```

With MCP, read `video.segment-quote` or preview `video.generate`. Execute only the approved one-use token. Use `video.segment-status` to recover a receipt.

### Project Aspect Ratio

Use `--aspect-ratio-code` in CLI commands, or `aspectRatioCode` in MCP parameters:

- Vertical 9:16: `portrait_9_16`.
- Horizontal 16:9: `landscape_16_9`.
- Other formats: select an enabled `aspectRatio[].code` returned by `ai-script start-parse` or `imports start-parse`; do not invent codes or use `ratioLabel`.

CLI `1.0.0-beta.9` also normalizes the known labels `9:16` and `16:9` to these codes. Explicit codes are preferred and work with older clients. Inspect the final create-project body in the dry-run; a local preview does not verify server-side availability.

### Video Remake And Episode Cuts

CLI `1.0.0-beta.10` adds `remake`, `remake-adapt` and `cuts`. Parsing a remake video and executing an adaptation charge credits: the agent must show the quote and get the user's copyright confirmation and credit cap first. Uploading an offline cut makes it the episode's published version immediately. These commands need the matching backend deployment; a 404 means the server does not offer them yet.

## Safety

- Use `--json` for agent calls.
- Run the exact command with `--dry-run` before replacing it with `--confirm`.
- Do not bypass CLI safety boundaries through raw API calls.
- Do not expose passwords, authorization codes, local configuration files, or tokens.
- Do not test destructive commands against valuable production projects.
- Brand association is available only during initial project creation.
- For script-based projects, use system extraction and parsing. Wait for each step to succeed before generating images. Parsing can consume credits. Only verified `free_create` projects support manual asset entry with `free-create` commands.
- Generating or attaching a video does not grant permission to post it. External posting requires separate approval and `publish:write`. Never silently replace scheduled posting with immediate posting.

Read [SKILL.md](./SKILL.md) for the full agent workflow.

## License

The Skill files in this repository are released under the [MIT-0 License](./LICENSE). This license does not cover the JianDan service, API, CLI implementation, trademarks, user accounts, quotas, or generated content. See [NOTICE](./NOTICE).
