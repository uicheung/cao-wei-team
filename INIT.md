# 曹魏全明星 AI 研发组织 · 上手指南（INIT）

> 新电脑、新项目，从这里开始。目标：最小配置跑通「曹操调度 → 七阶段 → BEADS 任务追踪」。

配套文档：
- `cao-wei-team/README.md` — 组织总览（角色/阶段/三工具协同）
- `cao-wei-team/ORCHESTRATION.md` — 自动化调度（BEADS 命令序列 / 回退 / 恢复）
- `cao-wei-team/MIGRATION.md` — 搬到新项目的迁移手册

---

## 一、一页看懂：到底装什么

| 层 | 项目 | 是否必装 | 说明 |
| --- | --- | --- | --- |
| **必装** | AI 编码器（CodeBuddy / Claude Code / Codex） | ✅ | 运行时本体 |
| **必装** | git | ✅ | BEADS 是 git-native |
| **必装** | Node.js 18+ | ✅ | metaswarm 脚本、`bd` 部分功能需要 |
| **必装** | BEADS（`bd` CLI） | ✅ | 任务状态追踪（第三期打通的核心） |
| **必装** | metaswarm 插件 | ✅ | 编排调度（`/metaswarm:*` 命令） |
| **随包离线** | superpowers（14 个） | ❌ 不用装 | 已打包进 `cao-wei-team/skills/superpowers/` |
| **随包离线** | 15 个自建专业 Skill | ❌ 不用装 | 已打包进 `cao-wei-team/skills/` |
| **可选** | ECC 套件（`.codebuddy/` 343 skills + 72 agents） | ☑️ 可选 | 曹魏自建 skill 引用了其中约 30 个（深度参考，非硬依赖） |
| **可选** | 用户级 skill（前端/行业 100+ 个） | ☑️ 可选 | 全局增强，非硬依赖 |
| **可选** | GitHub CLI（`gh`） | ☑️ 可选 | 仅 PR 自动化（`gh pr create` / pr-shepherd） |
| **可选** | Playwright | ☑️ 可选 | 仅 UI 截图评审 |
| **可选** | Dolt | ☑️ 可选 | 仅 BEADS server 模式（默认嵌入式 SQLite 用不到） |

**关键结论**：新电脑只装「编码器 + git + node + bd + metaswarm」五个必装项，再加上「拷贝 `cao-wei-team/` 目录」，团队即完整可用。superpowers 已随团打包，ECC 是锦上添花。

---

## 二、必装清单（核心运行时）

### 2.1 AI 编码器

任选其一（曹魏团队兼容三者）：

- **CodeBuddy**：通过其官方安装包 / IDE 插件
- **Claude Code**：`npm install -g @anthropic-ai/claude-code`
- **Codex**：`npm install -g @openai/codex`（或官方安装）

### 2.2 git

macOS / Linux：
```bash
brew install git        # macOS（亦可用 Xcode CLI tools）
# Linux: sudo apt-get install git / sudo dnf install git
```

Windows：`winget install --id Git.Git`，或从 git-scm.com 下载安装。

### 2.3 Node.js 18+

macOS / Linux：
```bash
brew install node       # 或用 nvm：nvm install --lts
```

Windows：`winget install --id OpenJS.NodeJS.LTS`，或官网 msi。

### 2.4 BEADS（`bd` CLI）

macOS / Linux：
```bash
curl -sSL https://raw.githubusercontent.com/steveyegge/beads/main/scripts/install.sh | bash
bd --version            # 验证，≥ 1.0.4（本项目用 1.3.x）
```

Windows：按 beads 官方仓库的 Windows 安装说明（或已在终端可用则跳过）。

> 备选：在 Claude Code 里 `/plugin install beads`（steveyegge/beads marketplace），会自动装 `bd` 并开启 `bd prime` 会话注入。

### 2.5 metaswarm 插件

在所用编码器的插件市场安装 `metaswarm`：

- **Claude Code**：
  ```bash
  claude plugin marketplace add dsifry/metaswarm-marketplace
  claude plugin install metaswarm
  ```
- **Gemini CLI**：`gemini extensions install https://github.com/dsifry/metaswarm.git`
- **Codex**：`npx metaswarm init`（或在插件市场选 metaswarm marketplace）
- **CodeBuddy**：在插件市场搜索并安装 `metaswarm`

装完后运行 `/metaswarm:setup`（或 `$setup`）初始化项目配置。

---

## 三、曹魏团队本体（拷贝即可，无需装）

整个团队是自包含的一个目录，从仓库/备份拷贝到新项目根目录：

```bash
cp -r /path/to/cao-wei-team ./cao-wei-team
```

内含：

```
cao-wei-team/
├── README.md            # 组织总览
├── COMMAND.md           # 军令系统 · 调度中枢
├── ORCHESTRATION.md     # 自动化调度手册
├── MIGRATION.md         # 迁移手册
├── state/stage-state.json   # 阶段状态机
├── agents/              # 11 个角色定义
├── skills/
│   ├── INVENTORY.md     # 技能清单与来源映射
│   ├── superpowers/     # 14 个（已离线打包，不用另装）
│   └── <15 个自建 Skill>
├── shared/              # 公共规范
├── workflows/           # 7 阶段工作流
└── templates/           # 产出模板
```

> 提示：若想让 CodeBuddy/Claude **自动识别**这些 skill（而不只是文档驱动），可把 `cao-wei-team/skills/` 下的目录软链或拷贝到 `~/.codebuddy/skills/`（用户级）或项目 `.codebuddy/skills/`。

---

## 四、可选增强

### 4.1 ECC 套件（`.codebuddy/`）

曹魏 15 个自建 skill 的「复用现有技能」表引用了约 30 个 ECC 项目级 skill（`api-design`、`architecture-review`、`change-impact`、`code-review`、`database-migrations`、`design-system`、`blueprint` 等）。**这些是深度参考，缺了曹魏本体仍能按自身步骤运行。**

新项目想启用，二选一：
1. 在新项目重装 ECC（`.codebuddy/` 自带 `install.js` / `install.sh`）。
2. 把常用 ECC skill 目录拷进 `cao-wei-team/skills/ecc/<name>/` 随团队分发。

### 4.2 用户级 skill（前端/行业）

`~/.codebuddy/skills/`（或 `~/.claude/skills/`）里的 skill 是全局增强。如需，把常用的（如 superpowers 官方、vue 全家桶、figma-d2c 等）克隆/拷贝进用户级 skills 目录即可。

### 4.3 其它按需工具

```bash
brew install gh                      # GitHub CLI，PR 自动化
npx playwright install chromium      # UI 截图评审
# dolt：仅 BEADS server 模式需要，默认模式跳过
```

---

## 五、新电脑上手步骤（完整命令）

```bash
# 1. 必装运行时（见第二、四节）
git --version && node --version && bd --version        # 三个都返回版本号
# 编码器与 metaswarm 插件在对应市场装好，跑一次 /metaswarm:setup

# 2. 拿到曹魏团队本体（git clone 或拷贝）
git clone <你的仓库> 或  cp -r <备份>/cao-wei-team .

# 3.（可选）装增强：ECC + 用户级 skill + gh
```

## 六、新项目上手步骤

```bash
cd <新项目根目录>

# 1. 拷贝团队本体
cp -r /path/to/cao-wei-team ./cao-wei-team

# 2. 初始化任务追踪（BEADS 需 git 仓库）
git init
bd init
mkdir -p .beads/knowledge      # 复刻 metaswarm 知识库结构

# 3. 重置上一项目的运行状态（编辑 cao-wei-team/state/stage-state.json）
#    currentStage→"requirement"、status→"idle"、stages.*→"pending"
#    beads.epicId→null、beads.taskMap→{}、tasks→[]、blockers→[]、rollbackLog→[]

# 4. 开跑
/metaswarm:start-task <需求描述>      # 或按 ORCHESTRATION.md 手动建 epic
```

## 七、安装验证清单

跑一节「健康检查」确认就绪：

- [ ] `git --version` 正常
- [ ] `node --version` ≥ 18
- [ ] `bd --version` ≥ 1.0.4，`bd init` 可在项目里成功
- [ ] metaswarm 插件已装，`/metaswarm:setup` 生成 `.metaswarm/project-profile.json`
- [ ] `cao-wei-team/` 目录存在且 `skills/superpowers/` 有 14 个子目录
- [ ] `state/stage-state.json` 已重置为 idle
- [ ] （可选）`gh --version`、`npx playwright --version`

全部通过 → 直接给曹操下第一个需求即可。