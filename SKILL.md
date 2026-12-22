---
name: jd-drama
description: Install and use jd-drama for JianDan short-drama projects, scripts, assets, storyboards, videos, brands and materials. Use for 剪单角色音色绑定、用录音音色按分镜台词说话、分镜资产库音频上传和生成视频时引用参考音频、视频发布、多平台定时发布、创作账号和播放数据查询. Check the installed CLI for supported commands.
metadata:
  openclaw:
    requires:
      bins:
        - jd-drama
---

# JianDan Short-Drama CLI

## Install And Start

1. Check `command -v jd-drama` and `jd-drama --version`.
2. This Skill requires CLI `1.0.0-beta.12` or newer. Only if missing or older, install with `npm install -g @flyengine/jd-drama-cli@beta` and verify the version.
3. Run `jd-drama --json doctor`. The public beta defaults to `https://jiandan.flyengine.cn/api`, the JianDan production environment.
4. Run `jd-drama auth login` only when `auth.browserAuthorization.needsLogin` is true, and let the user approve it in the JianDan browser page. On older CLIs without this field, check `auth status`: log in when `authMode` is `none` or the server explicitly rejects the refresh authorization. `authorized: false` alone can mean the agent cannot read the macOS Keychain, not that a new login is needed. Callers that have no TTY and cannot wait for browser approval may use `jd-drama auth login --no-wait`: it saves the pending request before printing the verification URL and exits immediately; after browser approval, call `jd-drama --json auth status` or `jd-drama --json release-check` to complete the exchange. When `pendingAuthorization` is true, respect `retryAfterSeconds` and do not start another login.
5. Run `jd-drama --json release-check` before live work and proceed only when `data.ok` is true.

Never ask for a JianDan password or Token. The CLI supports browser authorization only. Use `--json` for agent calls. Do not override the production API unless the user explicitly requests a local or test environment.

Codex, WorkBuddy and other local agents normally share `~/.jd-drama/config.json` and one browser authorization. Reuse it; do not log in again just because a different tool is starting a task. `auth logout` revokes this shared authorization for all tools, so never use logout/login as an automatic repair. For `credential_unavailable` or `refresh_unavailable`, inspect the diagnostic, obtain the agent's normal filesystem/Keychain permissions or resolve the network error, then retry the original command. Do not copy tokens or disable sandbox protections. After a server-confirmed revocation, coordinate a single reauthorization, then resume both tools. Missing brand/material scopes require one new browser approval, not a preceding logout.

```bash
npm install -g @flyengine/jd-drama-cli@beta
jd-drama --version
jd-drama --json skill doctor --target codex
jd-drama auth login
jd-drama --json release-check
```

## Discover And Read

Use `jd-drama --json subscription entitlements` to inspect the current user's plan (optional
`subscription:read` scope, not needed for ordinary drama commands). For video remake, use
`remake capabilities` and inspect `subscriptionAccess.enabled`, not just the service's `enabled`.
An active plan is not proof of a specific benefit, project access, available credits, or a team budget.
The server checks rights again on a write. A plan denial is not an expired login: do not retry,
log out, request payment, or try another endpoint. Only request additional scope with the user's approval.

```bash
jd-drama --json projects list --limit 10
jd-drama --json projects get <projectId>
jd-drama --json brands list --keyword "品牌名"
jd-drama --json materials folders
jd-drama --json materials list --limit 20
jd-drama --json assets summary <projectId>
jd-drama --json storyboard episodes <projectId>
jd-drama --json storyboard generation-config-options <projectId>
jd-drama --json tasks recovery-plan <projectId>
```

Use named commands first. `raw get` is only for missing read wrappers under `/user/ai-drama`, `/user/brands`, or `/user/material`; full URLs are forbidden.

## Create

Preview every write with `--dry-run`. Execute only after the user approves the exact action, using the same command with `--confirm`.

```bash
jd-drama --json ai-script create --idea "品牌短剧创意" --episode-count 10 --name "项目名" --generate --dry-run
jd-drama --json imports create-from-file ./script.md --name "项目名" --parse-assets --dry-run
```

`--parse-assets` follows the Web two-stage flow: wait for the outline, run free parent asset extraction, wait for success, then start charged deep asset parsing. For staged execution, use `assets extract`, `assets extraction-progress`, `assets parse`, and `assets parse-progress` in that order. This system parsing flow is required for uploaded, AI-generated, and secondary-created projects alike.

To associate a brand, resolve its ID and pass `--brand-id` plus `--brand-placement-depth auto|light|medium|heavy` during initial project creation. Do not change an existing project's brand.

Project framing uses `--aspect-ratio-code`, not a display label: prefer `portrait_9_16` for vertical 9:16 and `landscape_16_9` for horizontal 16:9. For other formats, select an enabled `aspectRatio[].code` from `ai-script start-parse` or `imports start-parse`; do not pass `ratioLabel` or invent codes. Explicit codes also work with older CLI releases. Inspect the final create-project body in the dry-run; a local preview does not check server-side availability.

```bash
jd-drama --json ai-script create-project --import-id <importId> --name "项目名" --aspect-ratio-code portrait_9_16 --dry-run
```

## Assets, Brands, And Materials

Roles, scenes, props, role appearances, and scene views must come from system asset extraction/parsing. Do not invent asset records, manually create them, or use direct API calls or episode materials to substitute for required parsed assets. The CLI and MCP do not expose manual creation. The matching backend update also rejects these requests for older CLI clients once deployed; do not rely on that server restriction during a staged rollout.

After the script and outline are ready, preview and confirm extraction, wait for successful extraction, then preview and confirm deep parsing. Deep parsing may consume credits and requires the usual user approval. Wait for parsing to succeed before editing parsed assets or generating their images. Do not treat an accepted task or existing parent records as proof that parsing is complete.

```bash
jd-drama --json assets extract <projectId> --dry-run
jd-drama --json assets extraction-progress <projectId>
jd-drama --json assets parse <projectId> --dry-run
jd-drama --json assets parse-progress <projectId>
jd-drama --json assets summary <projectId>
```

If extraction or parsing fails or misses an entity, inspect `tasks errors` and the saved script. Report the issue, correct the script when permitted, or retry the supported system stage with approval. Never fall back to manual asset creation. Edits to existing assets and their `regenerate-*` commands remain supported; do not fabricate asset IDs.

Brand profile and material-library CRUD are supported with the same preview/approval boundary. Brand create/update requires a JSON product array containing at least `name` and `thumbnailUrl` per product.

```bash
jd-drama --json brands create --name "品牌名" --products-file ./products.json --dry-run
jd-drama --json materials create-folder --name "产品资料" --dry-run
jd-drama --json materials upload ./product.pdf --dry-run
jd-drama --json materials create-text --title "产品卖点" --content-file ./selling-points.md --dry-run
```

## Edit Script Episodes

This works for generated scripts, parsed uploads, and secondary-created scripts. Read the current official episode first. Preview a complete replacement, then execute only after explicit approval.

```bash
jd-drama --json script episode <projectId> --episode-no 1
jd-drama --json script update-episode <projectId> --episode-no 1 --title "第1集：新的开始" --content-file ./episode-1.md --dry-run
jd-drama --json script verify-episode <projectId> --episode-no 1 --title "第1集：新的开始" --content-file ./episode-1.md --dry-run
jd-drama --json script versions <projectId> --episode-no 1
jd-drama --json script restore-version <projectId> --episode-no 1 --version-id <versionId> --dry-run
```

`update-episode` replaces the full official title and content and creates a version snapshot. `verify-episode` stages the same full edit and runs the Agent's `manual_verify` flow without directly saving it. These commands are available while the project remains in the script-outline stage. Prefer `--content-file` for long scripts. Restoring a version also creates a new revision. None of these actions automatically regenerates outline, assets, storyboards, or videos; inspect downstream content before continuing.

## Bind a recording as a role voice

Use for “把这段录音绑定给小林，只参考音色，台词按分镜来”. Prefer `assets bind-voice` over per-segment audio for a recurring speaker. Check that the local `--help` lists it.

1. Resolve the project and role from context. Use `assets roles` (page through `data.items[].role`) and `assets role` (`data.primaryAppearanceId`, `data.appearanceTree` and children). Match the actual appearance IDs in the intended shots via `video preview-payload` → `data.taskDraft.roleReferences`. For an unambiguous single appearance, proceed with the user's instruction. For multiple looks, follow the specified scope. Clarify only unresolved projects, names or variants. Binding affects future generation wherever that appearance is used in this project.
2. Use clean single-speaker MP3/WAV, up to 15 seconds and 15 MB. Requires ffprobe. Convert phone recordings such as M4A locally with FFmpeg to a new WAV if needed. For longer samples, select a clean excerpt from the intended speaker, report its time range and preserve the original. Resolve an uncertain speaker before binding.
3. Preview once. Check `data.target` (project, role, appearance, current voice) and `data.audioDurationSeconds`. For an authorized binding, repeat the same command replacing `--dry-run` with `--confirm --expected-fingerprint <data.fingerprint>`. A stale preview requires a fresh read. If only upload succeeded, read the appearance before retrying. Reuse the uploaded URL when still appropriate.

```bash
jd-drama --json assets roles <projectId> --page 1 --limit 50
jd-drama --json assets role <projectId> --role-id <roleId>
jd-drama --json assets bind-voice <projectId> --appearance-id <appearanceId> --file ./voice.wav --dry-run
jd-drama --json assets appearance <projectId> --appearance-id <appearanceId>
jd-drama --json video preview-payload <segmentId>
```

4. Verify `data.appearance.voiceSourceType` is `audio` and `voiceRefAudioUrl` matches the returned sample. Other appearances have independent settings. For each additional intended appearance of the same role, reuse the URL with `assets update-appearance <projectId> --appearance-id <id> --voice-source-type audio --voice-ref-audio-url <url> --dry-run`, check its existing voice and follow normal write approval.
5. Keep each shot's dialogue, duration and tags intact. Never transcribe the recording into dialogue, append an `<audio>` tag, replace a soundtrack or start generation as part of binding. For newly written shots, identify the speaking appearance with its resolved `<role>` tag and keep its scripted lines. Before generating, verify each intended shot's `taskDraft.audioReferences` by `appearanceId`, `voiceRefAudioUrl` and `audioNo`. Check `referenceAudios[audioNo - 1]`, the role's matching `【音频N】` and the original dialogue in `promptText`. On a missing reference check the role tag and avatar or persona mapping. If no shots exist yet, report the saved binding and defer shot checks. Apply the combined reference limits below. Voice similarity and verbatim delivery depend on the generation model.

## Storyboard Reference Audio

For reference audio during generation, check `jd-drama --help` for both commands below. The general materials library and `video replace-audio` serve different workflows.

1. Check `jd-drama --json storyboard materials <projectId> --episode-id <episodeId>` for an existing audio asset. Reuse its exact name or upload a new MP3/WAV (ffprobe required, 2–30 seconds, at most 15 MB).
2. Preview each needed write separately. After authorization, repeat that command with `--confirm --expected-fingerprint <data.fingerprint>` in place of `--dry-run`. Finish the upload before previewing the reference. On conflicts, re-read and review before retrying.

```bash
jd-drama --json storyboard upload-audio <projectId> --episode-id <episodeId> --file ./voice.wav --name "旁白" --dry-run
jd-drama --json storyboard reference-audio <projectId> --episode-id <episodeId> --segment-id <segmentId> --name "旁白" --dry-run
jd-drama --json video preview-payload <segmentId>
```

3. Reference once per requested segment. This preserves text and duration and appends `<audio>旁白</audio>` only if absent. For a specific line, place that tag beside the dialogue in the complete segment text instead. Keep other tags intact. The editor displays `@音频(旁白)`.
4. Before generating, verify the asset URL in `data.taskDraft.referenceAudios` and its matching 1-based `【音频N】` in `data.taskDraft.promptText`. Stop on a missing or ambiguous reference. Check the selected model separately. Count up to 3 distinct reference URLs including role voices and original audio, totaling at most 30 seconds for Seedance 2.5 or 15 seconds otherwise. Generate only when requested, following the usual video preview and approval steps.

## Storyboard And Video

```bash
jd-drama --json storyboard generation-config-options <projectId>
jd-drama --json storyboard generate <projectId> --episode-ids <episodeIdA>,<episodeIdB> --dry-run
jd-drama --json storyboard generate <projectId> --episode-ids <episodeIdA>,<episodeIdB> --use-seedance-25 --max-segment-duration-seconds 30 --dry-run
jd-drama --json storyboard regenerate-episode <projectId> --episode-id <episodeId> --use-seedance-25 --max-segment-duration-seconds 30 --dry-run
jd-drama --json storyboard unlock-video-model <projectId> --episode-id <episodeId> --dry-run
jd-drama --json storyboard optimize-segment <projectId> --episode-id <episodeId> --segment-id <segmentId> --dry-run
jd-drama --json storyboard update-segment <projectId> --episode-id <episodeId> --segment-id <segmentId> --duration-seconds 8 --text "完整分镜" --dry-run
jd-drama --json video generate <projectId> --episode-id <episodeId> --segment-ids <segmentId> --model-code <modelCode> --resolution 720p --dry-run
jd-drama --json video attach <projectId> --episode-id <episodeId> --segment-id <segmentId> --file ./segment.mp4 --dry-run
```

Storyboard generation defaults to Seedance 2.0 and always sends the required model switch. Before selecting Seedance 2.5, read `generation-config-options` and use one of its returned durations with both `--use-seedance-25` and `--max-segment-duration-seconds`.

`unlock-video-model` records that the user has confirmed switching one episode away from the Seedance 2.5 recommendation. It does not enable model access or spend generation quota.

Segment optimization returns a candidate but does not save it. Review the candidate, then preview and confirm `storyboard update-segment` separately.

## Creation Extensions (1.0.0-beta.10)

These additions require the matching CLI/MCP and backend upgrade; a 404 means the server has not deployed them yet. Check `jd-drama --help` or `jd_drama_capabilities` before use. Do not replace a missing operation with raw API calls. Models enabled for general image/video creation may not be enabled for short-drama production; follow server validation.

Default login retains the existing six drama/brand/material permissions. New operations require optional `persona:read`, `persona:write`, `persona:verify`, `model:read`, `task:read`, `task:cancel`, `task:promote`, `credit:read`, or `subscription:read`. On a missing-scope response, explain the permission and ask before requesting another browser approval. Never log out first. `auth login --scopes all` requests all supported permissions; a comma-separated `--scopes` list replaces the request, so include existing permissions the workflow still needs. MCP `jd_drama_auth_login` accepts `scopes: "all"` or an explicit array. Do not request all permissions automatically.

```bash
jd-drama --json models list --type image
jd-drama --json models get <modelCode> --type video
jd-drama --json credits balance
jd-drama --json credits summary --anchor-type drama_project --anchor-id <projectId>
jd-drama --json personas quota
jd-drama --json personas list --kind virtual --usable
jd-drama --json personas get <localUuid>
jd-drama --json personas upload --file ./portrait.png --kind virtual --name "角色人像" --dry-run
jd-drama --json personas wait <localUuid> --timeout 60 --dry-run
jd-drama --json assets bind-persona <projectId> --appearance-id <appearanceId> --persona-id <localUuid> --dry-run
jd-drama --json assets update-appearance <projectId> --appearance-id <appearanceId> --voice-description "成年女性，沉稳自然" --reference-image-urls '["https://example.test/reference.png"]' --dry-run
jd-drama --json assets regenerate-appearance <projectId> --appearance-id <appearanceId> --model-code <imageModelCode> --dry-run
```

- A persona is a portrait-library resource, not a new drama role. Bind only to an existing system-parsed appearance. `id` is the local UUID for management; `volcAssetId` is the provider ID used in `asset://...`. Never interchange them. Binding checks ownership and usability, including review, expiry, frozen grants and deleted provider copies. MCP execution rechecks the exact reference approved in preview.
- Uploads and renewals consume persona slots; `personas access` only means a grant existed, not that quota remains. `personas quota` is the current quota snapshot. Renewing changes the provider ID and does not rewrite old project references. Delete removes the provider copy, not the server's original image. Explain these effects before approval.
- For a real portrait, first read `personas real-status`. If verification is needed, preview and confirm `personas real-authorize`, show the returned URL/QR, and let the person complete verification. Use `real-poll` or bounded `real-wait` to continue, then upload with `--kind real`. Never impersonate the person, fabricate a verification result, or keep creating sessions while one is pending.
- Review refresh and verification polling use POST, so `personas refresh/wait/real-poll/real-wait` require normal preview and approval. Uploading a portrait does not mean its review passed. Check the latest status before binding. Persona list filters apply to at most 500 server-returned records; `truncated: true` means incomplete results.
- Existing asset edits support voice source/description/reference audio, up to nine reference images, and clearing fields with `""` or reference arrays with `[]`. Each `assets regenerate-*` accepts optional `--model-code`; regeneration may charge credits. Editing a description alone does not regenerate an image or video.
- `tasks list/get/wait/cancel` use general image/video task IDs, not short-drama task IDs. For short-drama progress, continue using the asset/storyboard/video commands. `wait` is bounded (default 60 seconds, max 600); `done` means a terminal state, not successful generation. Inspect `latest.status`/`standardStatus`; `timedOut` is not a provider failure. Never automatically resubmit on timeout, unknown status or cancel request. Cancellation and refund outcomes are determined by the server.
- Model configuration prices are not a final video quote. The existing asset/image estimate commands do not estimate every video model.

## Publish Videos To External Accounts

Check for `publish create` in `--help` or `publish.create` in MCP capabilities. Never use raw requests as a fallback. Creating, composing, uploading a cut or delivering a video does **not** authorize a public post. Clarify “发布版本” vs external posting when ambiguous.

1. Check `auth status`. Default grants do not include publishing. Reads need `publish:read`; posting also needs `publish:write`. After consent only, request the union of still-needed scopes and these scopes through browser login. Do not log out or automatically request all. Bind or renew platform accounts in JianDan or the publishing assistant, never by asking for credentials.
2. Run `publish accounts`. Select exact active IDs by platform and nickname (not openId). Resolve ambiguous users explicitly. Older servers without `assistPublishMode` support only immediate posts to Douyin, Kuaishou and Bilibili. Never replace a requested schedule with an immediate post. For drama use `cuts list` and pin an active cut ID. For chat use the conversation ID as projectId and video task ID as episodeId. For local video use `publish assets` or preview a separate `publish upload --file ...` (MP4/MOV ≤500 MB, ≤15 min). Upload is not posting.
3. Kuaishou and Bilibili require a cover. Preview `publish extract-cover` with the same source, then confirm and check coverUrl/failureReason before creating. For Bilibili select biliTid from `publish bilibili-types <socialAccountId>`. Use immediate or schedule (offset or Z; 3 hours to 14 days ahead). Douyin QR is immediate only. Video accounts (weixin_channels), Xiaohongshu and Douyin web accounts require a ready publishing assistant session.

```bash
jd-drama --json publish accounts
jd-drama --json cuts list "$PROJECT" --episode-id "$EPISODE"
jd-drama --json publish create --project-id "$PROJECT" --episode-id "$EPISODE" --cut-id "$CUT" --platform douyin --social-account-id "$ACCOUNT" --title "一杯咖啡的反转" --publish-mode immediate --dry-run
jd-drama --json publish create --source-type local_upload --asset-id "$ASSET" --targets-json '[{"platform":"weixin_channels","socialAccountId":"<id1>"},{"platform":"xiaohongshu","socialAccountId":"<id2>"}]' --title "一杯咖啡的反转" --publish-mode schedule --schedule-at "$ISO_TIME" --dry-run
jd-drama --json publish list --status in_progress
jd-drama --json publish wait "$JOB" --timeout 60
jd-drama --json publish stats "$JOB"
jd-drama --json publish analytics --platform douyin --from "$FROM" --to "$TO"
```

4. Show the source/version, each platform, account nickname and ID, public title, description, cover, category/tags, and exact time with zone. Get explicit approval for every target. Replace `--dry-run` with `--confirm --expected-fingerprint <data.fingerprint>` for create and upload; keep all other arguments unchanged. MCP uses `publish.create` with camelCase params and `targets` as an array. The preview token pins the fingerprint; never invent or reuse an approval.
5. Check each returned ID with `publish get` or `publish wait`. Only `published` is live. `awaiting_user`: ask the user to open the pending video on 剪单 → 账号运营 and scan in Douyin before expiry. Keep schemaUrl private; never send it to a QR website. `scheduled` and `reviewing` are handoffs, not successes. Never replay a batch after partial success, timeout or an uncertain response; reconcile `publish list` first. Preview and approve any new submission separately. Use `publish summary` or `stats` for saved metrics; `refresh-stats` contacts the platform and requires preview/approval.

## Video Remake, Adaptation And Episode Cuts (1.0.0-beta.10)

These use the existing drama permissions. Check `jd-drama --help` or `jd_drama_capabilities` first; a 404 means the server has not deployed them yet.

```bash
jd-drama --json remake capabilities
jd-drama --json remake upload --file ./reference.mp4 --dry-run
jd-drama --json remake get <taskId>
jd-drama --json remake analyze <taskId> --copyright-confirmed --max-credits <cap> --dry-run
jd-drama --json remake wait <taskId> --timeout 300
jd-drama --json remake-adapt sessions <projectId> --episode-id <episodeId>
jd-drama --json remake-adapt session <projectId> --episode-id <episodeId> --session-id <sessionId>
jd-drama --json remake-adapt chat-quote <projectId> --episode-id <episodeId> --session-id <sessionId> --message "把产品换成我们的保温杯"
jd-drama --json remake-adapt chat <projectId> --episode-id <episodeId> --session-id <sessionId> --message "把产品换成我们的保温杯" --dry-run
jd-drama --json remake-adapt plan-quote <projectId> --plan-id <planId> --model-code <videoModel> --resolution 720p
jd-drama --json remake-adapt execute <projectId> --plan-id <planId> --model-code <videoModel> --resolution 720p --dry-run
jd-drama --json remake-adapt versions <projectId>
jd-drama --json cuts list <projectId> --episode-id <episodeId>
jd-drama --json cuts upload <projectId> --episode-id <episodeId> --file ./final.mp4 --editor-note "调色终版" --dry-run
```

- Upload accepts mp4/mov up to 500MB (over 40MB is compressed server-side) and 300 seconds and only returns a quote. Analysis is paid: show `quote.estimatedCredits` (and `typicalCredits` when present), and let the user choose the credit cap and personally confirm they may use and adapt the video. Never pass `--copyright-confirmed` or raise the cap without that confirmation. The server rejects the call if the current quote exceeds the cap.
- After a successful parse the server creates the project, episodes, original-clip assets and storyboard segments by itself. If project creation fails, offer `remake retry` to resume from the failed step without paying for analysis again.
- For deletion, read `remake get <taskId>` and check `deletionMode`. Stop on `blocked` or missing. Preview `remake delete <taskId> --mode record|source --dry-run` with ONE explicit mode: record removes history but keeps the original; source removes the original too. Show that consequence; confirm using the same task and mode only after approval. If scope changes or the server returns 409, stop and ask again. Never substitute source for record.
- For multi-episode work, resolve the user's episode first. Read its sessions, let the user select the conversation when ambiguous, then read its detail. Continue with the same project, episode and session IDs. An explicitly new chat takes the episode ID without a session ID. Never fall back to episode 1, open a new chat or retry a paid turn on error. Pipeline `resume` does not resume a conversation.
- Before each adaptation message use `remake-adapt chat-quote`. Show the account, estimate and per-message limit. Only after consent, send the same message and options with `chat --quote-key <key> --confirm`. A response may incur charges even when interrupted.
- Show the proposal and run `remake-adapt plan-quote` with the exact assets, model and resolution. Review every image and segment, balance, total and expiry before `execute --quote-key <key> --confirm`. Optional `--segment-nos 1,3` limits automatic video jobs only. The whole plan and all image changes still apply. Original start frame and audio are disabled by default.
- After an uncertain execution use `remake-adapt plan-result --plan-id <id>`. Use `versions` to follow progress. Re-price remaining work with `resume-quote` before `resume --quote-key <key> --confirm`. Switch back with `switch-version`. Never substitute the old `quote` unit prices for a confirmed quote.
- Workspace only: if `--help` lists it, preview `remake-adapt rename-version <projectId> --version-id <id> --label "新名称" --expected-label "原名称" --dry-run`. The expected value is the exact `versions` label (including spaces or an empty string). Confirm only after approval of both names. On 409, refresh and ask again. Never use `switch-version` to rename.
- `cuts upload` (mp4/mov up to 500MB, 15 minutes) makes the offline edit the published version of that episode immediately. Archiving the current cut makes the newest active cut current. Confirm before both.

## Drafts, Audio, Depersonify And Persona Library (1.0.0-beta.11)

Check `jd-drama --help` first. Missing endpoints on older servers are not an invitation to bypass the CLI.

```bash
jd-drama --json video generate <projectId> --episode-id <episodeId> --segment-ids <id> --model-code <model> --resolution 720p --draft --dry-run
jd-drama --json video promote-draft-hd <projectId> --episode-id <episodeId> --segment-id <segmentId> --dry-run
jd-drama --json video voices <projectId>
jd-drama --json video replace-audio <projectId> --episode-id <episodeId> --segment-id <segmentId> --mode dub --lines-json '[{"text":"你好","voice":"<voiceId>","startSeconds":0.5}]' --dry-run
jd-drama --json remake-adapt quality-check <projectId>
jd-drama --json remake-adapt depersonify-preview <projectId>
jd-drama --json persona-library list --gender 女
jd-drama --json assets bind-persona <projectId> --appearance-id <appearanceId> --volc-asset-id <assetId> --dry-run
```

- A draft is a cheaper preview. Promoting it (`video promote-draft-hd`, or `tasks promote-final` for general tasks with `task:promote`) creates a separately charged 1080p/final task; the draft stays until the final succeeds. Show the price and get approval.
- Audio replacement never charges credits and keeps history as a new current version. `original` only works for remake segments. Uploaded audio is mp3/wav up to 15MB and 15 seconds. For dubbing take voice IDs from `video voices`; `video speech-preview --out sample.mp3` lets the user hear one.
- `remake-adapt quality-check` only reads frames (no credits, cached per video). Treat its findings as hints for the user, not automatic regeneration triggers. `stale-segments` lists videos generated before an asset image changed.
- Depersonify is for segments rejected because reference images show real people. Read `depersonify-status`/`depersonify-preview`, show the rejected segments, detected materials, persona choices, remaining persona quota and image price, and let the user choose personas for roles (`--roles-json` with `appearanceId` and `volcAssetId` from the preview). Execution snapshots a version, redraws materials, binds personas and regenerates those segments; it charges credits and new faces use persona quota.
- `persona-library list` returns your private entries first and then public ones (`mine`). `assets bind-persona --volc-asset-id` only accepts an ID found there; `--persona-id` still binds an owned portrait. `assets upload-to-persona-library` uploads a role appearance image using a persona quota slot; bind after review passes. `persona-library create` only registers an existing provider asset and uses no quota.

## Boundaries

- Treat the current npm package as a public beta connected to production user data and real quotas.
- Do not expose credentials or config file contents.
- Do not bypass `--dry-run` and `--confirm` with direct API calls.
- Do not run task retry, generic asset generation, or raw non-GET requests as live writes.
- Diagnose failures with `tasks errors` or `tasks recovery-plan` before retrying work.
