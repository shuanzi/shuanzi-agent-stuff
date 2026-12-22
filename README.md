# shuanzi-agent-stuff

个人 AI Agent 工具集：存放自用的 Codex Hook 和 Agent Skill。

## 仓库结构

```text
├── codex_pets/ # Codex 自定义 Pet 包与可追溯生成记录
├── hooks/     # Codex 等客户端的 Hook 工具包
├── archive/   # 仅存档，安装器不读取
└── skills/    # 可复用的 Agent Skill（含 SKILL.md 定义）
```

## Hooks

### [codex-feishu-hook](hooks/codex-feishu-hook/)

Codex 完成一轮工作后，通过飞书群自定义机器人发送完成通知卡片。

- 通过 Codex 用户级 `Stop` Hook 触发，不修改现有 `~/.codex/config.toml` 或顶层 `notify`。
- 支持飞书机器人签名校验；标签、工作目录和最终回复摘要可开关、可裁剪。
- 运行时只依赖 Python 标准库；网络失败只写本地日志，不阻塞 Codex。
- 安装脚本幂等合并 `~/.codex/hooks.json`，不覆盖无关 Hook。

使用与安装详见 [hooks/codex-feishu-hook/README.md](hooks/codex-feishu-hook/README.md)。

## Codex Pets

`codex_pets/` 存放采用 Codex v2 sprite 合同的自定义 Pet：每个最终 atlas 为 `1536×2288` 的 `8×11` 网格，并在 `pet.json` 中声明 `spriteVersionNumber: 2`。

- `niulai/`：可直接安装的黄角牛 Pet 包。
- `claude-code-3d-pet-run/`：Claude Code 3D 的可追溯生成记录；最终 v2 atlas 位于 `final/spritesheet-extended.webp`，并保留 prompts、逐帧素材和 QA 证据。

可按以下方式安装：

```bash
# 黄角牛
PET_DIR="${CODEX_HOME:-$HOME/.codex}/pets/huangjiaoniu"
mkdir -p "$PET_DIR"
cp codex_pets/niulai/pet.json codex_pets/niulai/spritesheet.webp "$PET_DIR/"

# Claude Code 3D
PET_DIR="${CODEX_HOME:-$HOME/.codex}/pets/claude-code-3d"
mkdir -p "$PET_DIR"
cp codex_pets/claude-code-3d-pet-run/final/pet.json "$PET_DIR/"
cp codex_pets/claude-code-3d-pet-run/final/spritesheet-extended.webp "$PET_DIR/spritesheet.webp"
```

## Skills

安装器只枚举 `skills/` 下的技能。通用技能由 agent-home-repo 在自己的 `.agents/skills/` 中维护。行业报告技能已停用，原包仅在 [archive/skills/industry-report](archive/skills/industry-report/) 存档，安装时即使选全部也不会包含它。

### [travel-reimbursement](skills/travel-reimbursement/)

通过逐轮问答收集人员、行程、票据和支付截图，支持从零开始或先提供一批材料，已有记录时从缺项继续。依据中国科学院软件研究所智能软件研究中心的离线资料核对费用并填写原版 Word，关键电子材料补齐后生成可交给组秘核验的 ZIP，另列账号填写、线下签字和纸质原件交接等人工待办。

调用：`$travel-reimbursement 帮我报销这次出差`。可由下方交互式安装器安装，或复制完整技能目录到客户端的 skills 加载路径。包含脱敏空白模板、离线参考及仅依赖 Python 标准库的填表和打包脚本；规则来源维护日期为 2026-10-23，未重新核验现行效力，其他单位不能直接套用。整理材料不包含发送、ARP 提交或支付。

聚焦测试：`python3 -m unittest discover -s skills/travel-reimbursement/scripts -p 'test_*.py' -v`。

### [wechat-article-workflow-co-gemini](skills/wechat-article-workflow-co-gemini/SKILL.md)（已退场归档）

公众号、小红书和 X 写作可交给 Orca Bot「自媒体写手」，在 `media-playground` 中统一按 `.agents/skills/content-team-workflow/SKILL.md` 和 `content-team/00-profile/` 执行。旧流程仅供该项目之外的独立场景手工参考，不再由 Home 链接或作为自动备用代写路径。

归档脚本测试：`python3 -m unittest discover -s skills/wechat-article-workflow-co-gemini/scripts -p 'test_*.py' -v`。

### [import-pay-check-to-lark-base](skills/import-pay-check-to-lark-base/)

将支付账单导入飞书多维表格（Base）个人账本：自动识别账单、净额去重、脱敏预览确认后写入。v1 仅支持微信支付 XLSX 格式，保留 adapter 扩展接口。

## 使用方式

在仓库根目录运行交互式安装脚本：

```bash
./install.sh
```

安装器会自动识别当前环境已安装的 Agent（Claude Code、Codex），也支持安装到通用 Agent 目录（`~/.agents/`）；可逐项勾选要安装的 hooks 和 skills。重复执行时同名内容会被覆盖，以最后一次安装为准。

**请逐项勾选在用技能，跳过已归档的 `wechat-article-workflow-co-gemini`。** 安装器按目录枚举技能，选择 `all` 仍会包含归档目录。

也可以用环境变量覆盖目标目录：`CLAUDE_HOME`、`CODEX_HOME`、`AGENTS_HOME`。

注意：当前 hooks 仅支持 Codex；选择其他 Agent 时会自动跳过 hooks，只安装 skills。

如需单独安装，仍可按各子目录 README 操作：Hooks 进入对应目录运行 `install.sh`；Skills 将对应目录放入 Agent 客户端的 skills 加载路径，由客户端按 `SKILL.md` 的 `description` 自动匹配触发。
