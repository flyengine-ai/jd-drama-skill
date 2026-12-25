# 剪单短剧 Skill

剪单官方 Skill，让 Codex、OpenClaw、TRAE 等智能体通过 `jd-drama` CLI 调用剪单。你可以从营销创意开始对话，直接生成海报或视频，也可以把剧本做成多集短剧。

[English](./README.md)

## 当前状态

- Skill 版本：[1.0.0-beta.17](https://github.com/flyengine-ai/jd-drama-skill/releases/tag/v1.0.0-beta.17)
- CLI 最低版本：`@flyengine/jd-drama-cli@1.0.0-beta.17`
- 配套 MCP：`@flyengine/jd-drama-mcp@0.1.0-beta.12`（可选）
- 服务地址：[jiandan.flyengine.cn](https://jiandan.flyengine.cn/)
- 发布阶段：公开测试

CLI 默认连接正式环境，使用真实项目和创点。写操作先用 `--dry-run` 预览，用户明确同意后再用 `--confirm`。新命令需要配套后端，遇到接口未部署时请停止，不要绕过报价或改用原始接口。

## 选择创作方式

| 目标 | 从哪里开始 |
| --- | --- |
| 策划营销内容 | 用 `chat` 讨论需求、审核文案、继续已有对话。对话里的生成建议不代表已下单。 |
| 直接生成海报或视频 | 无需建短剧项目。用 `image quote` 或 `video quote` 询价，再用报价 ID 预览对应的 `create` 命令。 |
| 使用剪单站内技能 | 用 `creative list` 和 `creative info` 查看当前组合技能及参数。口播视频使用 `spoken`，产品发布会视频使用 `launch`。 |
| 新建短剧 | 空白项目用 `free-create`，从创意写剧本用 `ai-script`，导入剧本用 `imports`，改编已获授权的视频用 `remake`。 |
| 制作分集视频 | 编辑剧本和资产、绑定角色音色、设置 Seedance 分镜、核对参考素材和逐镜报价。上传参考音频需安装 FFmpeg 的 `ffprobe`。 |
| 管理成片和对外发布 | 切换剧集成片版本不会对外发视频。使用 `publish` 前单独核对账号、版本、内容和发布时间。 |

通过 `projects`、`brands`、`materials`、`personas`、`models` 和 `credits` 查看项目、品牌、素材、人像、模型和创点。按需申请对应权限。

## 安装 CLI

```bash
npm install -g @flyengine/jd-drama-cli@beta
jd-drama --version
```

## 安装 Skill

### Codex

```bash
jd-drama --json skill install --target codex --scope user --dry-run
jd-drama --json skill install --target codex --scope user --confirm
```

### OpenClaw

```bash
jd-drama --json skill install --target openclaw --scope user --dry-run
jd-drama --json skill install --target openclaw --scope user --confirm
```

### TRAE

在目标项目目录中执行：

```bash
jd-drama --json skill install --target trae --scope project --project-dir . --dry-run
jd-drama --json skill install --target trae --scope project --project-dir . --confirm
```

### WorkBuddy

在目标项目目录中执行诊断，并按返回提示同步 WorkBuddy harness：

```bash
jd-drama --json skill doctor --target workbuddy
```

也可通过智能体的 GitHub 安装功能导入本仓库根目录下的 [SKILL.md](./SKILL.md)，或下载 [beta.17 技能压缩包](https://github.com/flyengine-ai/jd-drama-skill/releases/download/v1.0.0-beta.17/jd-drama-skill-v1.0.0-beta.17.zip)。压缩包内只有一个 `jd-drama/` 目录，不含 CLI 程序。

**从旧版升级：** 更新 CLI 不会自动替换已安装的 Skill。以 Codex 为例，运行 `jd-drama --json skill doctor --target codex`。如有差异，先看安装预览并备份本地修改，再按需在确认安装命令中添加 `--force`。WorkBuddy 请按上面的同步提示操作。

## 网页授权

```bash
jd-drama --json doctor
# 仅在 auth.browserAuthorization.needsLogin 为 true 时登录：
jd-drama auth login
jd-drama --json release-check
```

授权在剪单网页完成。不要向智能体提供剪单密码、手工复制的 Token、授权码或本地配置文件。

WorkBuddy 等无法持续等待网页授权的连接器，可在上述 CLI 版本中使用非阻塞授权：

```bash
jd-drama auth login --no-wait --no-open
# 用户在浏览器批准后：
jd-drama --json auth status
jd-drama --json release-check
```

CLI 会先保存待完成的授权请求，再输出独立一行的授权链接并退出。用户批准后，状态检查、诊断或发布检查会完成登录。`pendingAuthorization` 为 true 时，按 `retryAfterSeconds` 等待，不要反复发起登录。待完成的授权与已保存凭据按配置文件及 API 环境隔离，并发状态检查共用凭据锁。MCP `0.1.0-beta.6` 及以上版本的 `jd_drama_auth_login` 自动使用此流程，网页批准后调用 `jd_drama_status` 即可完成登录。

本机多个智能体通常共用一次网页授权。先检查 `jd-drama --json doctor`，仅在 `auth.browserAuthorization.needsLogin` 为 true 时登录。不要自动退出再登录：退出会撤销所有工具共用的授权。文件、钥匙串权限或网络异常应先按诊断处理后重试。缺少品牌与素材库权限时只需重新完成一次网页批准，无需先退出。

## 快速验证

```bash
jd-drama --json projects list --limit 10
jd-drama --json brands list --limit 10
jd-drama --json materials folders
jd-drama --json ai-script options
```

只预览创建计划，不写入数据：

```bash
jd-drama --json ai-script create \
  --idea "一支突出产品卖点的都市反转营销短剧" \
  --episode-count 1 \
  --name "CLI公测项目" \
  --aspect-ratio-code portrait_9_16 \
  --generate \
  --dry-run
```

### 自由创作与分镜报价

空白项目跳过剧本解析。下面前两条命令用于查询配置、预览建项。第三条单独演示已有分镜的静音样片预览。请替换项目、剧集、分镜 ID 和模型编码，并确认所选模型支持该样片分辨率。

```bash
jd-drama --json free-create options
jd-drama --json free-create create --name "Morning Coffee" --aspect-ratio-code 9:16 --dry-run

jd-drama --json video generate PROJECT_ID --episode-id EPISODE_ID \
  --segment-ids SEGMENT_ID --model-code MODEL_CODE --resolution 480p \
  --draft --audio false --dry-run
```

1. 使用项目所有者账号，需 `drama:read` 和 `drama:write`。登录后，生成预览的 `data.quote` 会显示实时报价。只询价时用 `video segment-quote`，保留相同参数但不加写入开关。独立视频的 `video quote` 不适用于短剧分镜。
2. `linkedAssets` 是本集关联资产。请逐镜查看实际引用、图片编号和拦截原因。缺图先补图，标签未命中先修正。只有明确接受人物外观可能变化时才加 `--allow-text-only`。需要静音时，预览和提交都传 `--audio false`，先移除冲突的参考音频。
3. 核对模型、时长、分辨率、样片模式、声音、素材和总创点。离线或被拦截的预览不能提交。用户同意后，保留所有参数，把 `--dry-run` 替换为 `--confirm --quote-key APPROVED_QUOTE_KEY`，其中报价摘要取自 `data.quote.quoteKey`。锁价不会预扣创点，提交时如有变化，需重新预览和确认。
4. 如果提交超时，先用原报价摘要逐镜查单，不要直接重试：

```bash
jd-drama --json video segment-status PROJECT_ID --episode-id EPISODE_ID \
  --segment-id SEGMENT_ID --quote-key ORIGINAL_QUOTE_KEY
```

MCP 可读取 `video.segment-quote` 或预览 `video.generate`，确认后仅执行对应的一次性审批凭证。用 `video.segment-status` 核查原任务。

### 项目画幅

CLI 使用 `--aspect-ratio-code`，MCP 使用 `aspectRatioCode` 参数：

- 竖屏 9:16：`portrait_9_16`。
- 横屏 16:9：`landscape_16_9`。
- 其他画幅：从 `ai-script start-parse` 或 `imports start-parse` 返回的 `aspectRatio[].code` 中选择已启用项，不要自行拼接编码或传入 `ratioLabel`。

CLI `1.0.0-beta.9` 也会将已知标签 `9:16`、`16:9` 自动转换为上述编码。建议直接使用编码，兼容旧版客户端。预览时检查最终创建项目的请求内容；本地预览不会校验服务端是否已启用该画幅。

### 视频复刻与成片版本

CLI `1.0.0-beta.10` 新增 `remake`、`remake-adapt`、`cuts` 命令。解析复刻视频、执行改编方案会扣积分：Agent 必须先展示报价，并由用户确认版权和费用上限。上传线下剪辑版后会立即成为本集的发布版本。这些命令需要后端同步部署；返回 404 表示服务端暂未提供。

## 安全边界

- 智能体调用统一使用 `--json`。
- 写操作先用 `--dry-run`，确认后再使用 `--confirm`。
- 不通过原始接口绕过 CLI 的安全限制。
- 不泄露密码、授权码、本地配置文件或 Token。
- 不在重要的正式项目上测试删除和批量修改。
- 品牌只能在第一次创建项目时关联。
- 剧本项目必须先由系统提取资产，再进行深度解析。每一步成功后方可继续，深度解析可能消耗创点。只有已核实的 `free_create` 自由创作项目可通过 `free-create` 命令手动补录资产。
- 生成或关联视频不代表同意对外发布。对外发布需要另行确认并取得 `publish:write` 权限；不支持定时发布时，不得擅自改为立即发布。

完整智能体工作流见 [SKILL.md](./SKILL.md)。

## 使用许可

本仓库中的 Skill 文件按 [MIT-0 许可证](./LICENSE)发布。该许可证不适用于剪单服务、API、CLI 实现、商标、用户账号、额度或生成内容，具体边界见 [NOTICE](./NOTICE)。
