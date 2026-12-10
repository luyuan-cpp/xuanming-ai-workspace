# 必装 AI Agent Skills 清单（基础工程 8 仓 80 项 + 游戏开发全量 38 仓 96 项直装 + 总路由，三端统一防截断版）

> 对应根索引 [AGENTS.md §1 / §4](../../AGENTS.md)。**每次换新电脑或接入新 AI Agent（Codex / Claude Code / Antigravity / Gemini CLI / Cursor / Copilot）前，按本文件装齐全部基础工程 Skills 与游戏开发 Skills（来源：`https://github.com/luyuan-cpp/gamedev-agent-skills-list`）。**
> **为什么采用「全量仓落盘 + 核心直装 + 超级总路由 (`gamedev-skills-hub`)」两层架构**：直接把 38 个仓库全部 1,500+（含 `sickn33` 万级索引）塞进单一 `skills/` 目录会瞬间挤爆上下文预算并把 `ponytail` / `graphify` / `verification-before-completion` 挤出列表；采用两层架构后，**38 仓 100% 安装在 `~/.agents/gamedev-skills-repos/`**，同时 **96 项高杠杆游戏开发核心 Skill + 38 仓总路由 Skill 同步装进 Codex / Claude Code / Antigravity / Copilot**，实现三端开箱即用、零冲突、零截断。

选型标准与本仓技术选型一致：**负责人指定核心 Skill + GitHub ≥ 2 万 Star 的高口碑代码工程 Skill**。任何外部 Skill 与本仓 `AGENTS.md` 冲突时，一律以本仓 `AGENTS.md` 为准（完整冲突裁决顺序见 [ai-skills-ranking.md](ai-skills-ranking.md)）。

> **权限与三端同步提醒**：
> - 遵循 [naming-and-boundaries.md](naming-and-boundaries.md)，新机器初始化或缺失必装 Skill 时，由开发者确认/授权后按第 2 节与第 6 节脚本安装。
> - 基础通用编码 80 项默认同步到 `claude-code / gemini-cli / antigravity / cursor / github-copilot`；**游戏开发全量 38 仓（96 项核心直装 + `gamedev-skills-hub` 总路由）经由 `scripts/install-gamedev-skills.ps1` 同步至 `Codex / Claude Code / Antigravity / Copilot / ~/.agents/skills` 全端可用**（2026-12-09 负责人确认）。

## 1. 必装仓库总表（8 个仓库，白名单精选 80 个 Skills + CLI）

> 精简校准日期：2026-11-26（梯队排序与同域唯一默认主选见 [ai-skills-ranking.md](ai-skills-ranking.md)）。

| 序号 | 仓库 / 工具 | GitHub 地址 | Stars（2026-11） | 精选数量 | 核心用途 |
|---:|---|---|---:|---:|---|
| 1 | **mattpocock/skills**（指定必装） | https://github.com/mattpocock/skills | ~32.9 万 | 9 | 设计拷问、垂直切片 TDD、架构重构、领域建模、一手调研、PR |
| 2 | **DietrichGebert/ponytail**（指定必装） | https://github.com/DietrichGebert/ponytail | ~19.6 万 | 6 | 懒惰资深工程师模式：最小完整改动、反过度工程、全链路审计评审 |
| 3 | **obra/superpowers** | https://github.com/obra/superpowers | ~32.3 万 | 9 | 交付前实跑验真、四阶段根因排障、分步计划、子 Agent 双门禁并行 |
| 4 | **affaan-m/ECC** | https://github.com/affaan-m/ECC | ~30.8 万 | 31 | 对抗验证（Santa/GAN/Council）、安全/上线体检、C++/Go/Java/Python/C#/DB/K8s/逆向 |
| 5 | **anthropics/skills** | https://github.com/anthropics/skills | ~19.8 万 | 8 | 官方 Skill 创建评测、高质量前端 UI、Playwright、MCP、Excel/PDF/Word/PPT |
| 6 | **addyosmani/agent-skills** | https://github.com/addyosmani/agent-skills | ~11.9 万 | 6 | 证伪挑刺、五维代码评审、能力地图 Spec、性能/可观测/上下文工程 |
| 7 | **wshobson/agents** | https://github.com/wshobson/agents | ~4.3 万 | 10 | AI 暗病扫描、竞争假设并行排障、Unity ECS、内存安全、Go/Python/SQL/协议逆向 |
| 8 | **Graphify-Labs/graphify**（`graphifyy`） | https://github.com/Graphify-Labs/graphify | ~15.1 万 | 1（CLI + Skill） | 本地确定性 AST 解析，将代码库/文档/Schema 转为可查询知识图谱 |

### 附：其他按需可选（≥ 2 万 Star，默认不装）
- **Egonex-AI/Understand-Anything**（https://github.com/Egonex-AI/Understand-Anything ，~9.3 万 star）：代码库交互式知识图谱。
- **JuliusBrussee/caveman**（https://github.com/JuliusBrussee/caveman ，~12.2 万 star）：压缩 Agent 冗余输出与工具上下文消耗。
- **garrytan/gstack**（https://github.com/garrytan/gstack ，~14.2 万 star）：多角色虚拟工程团队工作流（需 Bun 环境）。
- **sickn33/agentic-awesome-skills** / **VoltAgent/awesome-agent-skills** / **github/awesome-copilot**：大型索引目录，按需单技能挑选，**严禁整仓 `-s *` 盲装**。

## 2. 新电脑 / 新 Agent 一键安装脚本（Windows PowerShell，白名单模式）

前置依赖：已安装 `git`、`node`（含 `npx`）、`python`（含 `pip` 或 `uv`）。注意目标 Agent 不含 `codex`，避免覆盖 Codex 独立作图技能目录。

```powershell
# ============================================================
# 1. 白名单安装 7 个 GitHub Skill 仓库（同步到 claude-code / gemini-cli / antigravity / cursor / github-copilot，不含 codex）
# ============================================================
$agents = "claude-code gemini-cli antigravity cursor github-copilot"

$directRepos = @{
    "mattpocock/skills"        = "codebase-design domain-modeling grill-me grilling improve-codebase-architecture pr research tdd writing-for-agents"
    "DietrichGebert/ponytail"  = "ponytail ponytail-audit ponytail-debt ponytail-gain ponytail-help ponytail-review"
    "obra/superpowers"         = "dispatching-parallel-agents executing-plans finishing-a-development-branch receiving-code-review subagent-driven-development systematic-debugging using-git-worktrees verification-before-completion writing-plans"
    "addyosmani/agent-skills"  = "code-review-and-quality context-engineering doubt-driven-development observability-and-instrumentation performance-optimization spec-driven-development"
}
foreach ($kv in $directRepos.GetEnumerator()) {
    cmd /c "npx --yes skills add $($kv.Key) -g -a $agents -s $($kv.Value) -y --copy"
}

# 大型仓库先浅克隆再本地白名单安装，避免默认 300s 克隆超时
$largeRepos = @{
    "anthropics/skills" = "docx frontend-design mcp-builder pdf pptx skill-creator webapp-testing xlsx"
    "affaan-m/ECC"      = "continuous-learning-v2 conventional-commit-review council council-multi-model cpp-coding-standards cpp-testing csharp-testing database-migrations docker-patterns dotnet-patterns gan-style-harness golang-patterns golang-testing java-coding-standards kubernetes-patterns latency-critical-systems leanrea mysql-patterns production-audit python-patterns python-testing redis-patterns santa-method search-first security-review skill-stocktake springboot-patterns springboot-tdd springboot-verification strategic-compact terminal-ops"
    "wshobson/agents"   = "ai-debt-detector async-python-patterns go-concurrency-patterns memory-safety-patterns parallel-debugging protocol-reverse-engineering python-performance-optimization sql-optimization-patterns unity-ecs-patterns uv-package-manager"
}
foreach ($kv in $largeRepos.GetEnumerator()) {
    $dir = Join-Path $env:TEMP ("skill-" + ($kv.Key -replace "/", "-"))
    if (Test-Path $dir) { Remove-Item -Recurse -Force $dir }
    git clone --depth 1 --filter=blob:none "https://github.com/$($kv.Key).git" $dir
    cmd /c "npx --yes skills add `"$dir`" -g -a $agents -s $($kv.Value) -y --copy"
    Remove-Item -Recurse -Force $dir
}

# ============================================================
# 2. 安装 Graphify CLI 及各 Agent Skill
# ============================================================
pip install --user graphifyy   # 或: uv tool install graphifyy
graphify install --platform claude
graphify install --platform antigravity-windows
graphify install --platform copilot
graphify install --platform agents
# 注：--platform gemini / cursor 会在当前目录生成 GEMINI.md / .cursor/rules/graphify.mdc，按需在具体仓库根目录内执行

# ============================================================
# 3. 原生插件去重（装了 Claude/Antigravity 原生 ponytail 插件后必跑，消除双份同名冲突）
# ============================================================
$ponytailSkills = @("ponytail","ponytail-audit","ponytail-debt","ponytail-gain","ponytail-help","ponytail-review")
if (Test-Path "$env:USERPROFILE\.gemini\config\plugins\ponytail\skills") {
    $ponytailSkills | ForEach-Object { Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\skills\$_" -ErrorAction SilentlyContinue }
}
if (Get-ChildItem "$env:USERPROFILE\.claude\plugins\cache\ponytail\ponytail\*\skills" -ErrorAction SilentlyContinue) {
    $ponytailSkills | ForEach-Object { Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\$_" -ErrorAction SilentlyContinue }
}
```

### 各 Agent 原生插件补充（推荐仅装 `ponytail` 规则插件，不叠加其他重型全局插件）
- **Claude Code**（在会话内执行）：
  ```text
  /plugin marketplace add DietrichGebert/ponytail
  /plugin install ponytail@ponytail
  ```
- **Antigravity**：`ponytail` 原生规则插件放在 `~/.gemini/config/plugins/ponytail/`（含 `plugin.json`、`rules/AGENTS.md`、`skills/`），其余 74 个技能在 `~/.gemini/config/skills/`。

## 3. 安装验收与零冲突检查

执行以下命令核对各目录数量与重名状态：
- `~/.agents/skills`：**80**（总事实源）
- `~/.copilot/skills`：**80**（无原生插件，完整 80 项）
- `~/.claude/skills`：**74**（+ 原生 `ponytail` 插件 6 项 = **80**，零重名）
- `~/.gemini/config/skills`：**74**（+ 原生 `ponytail` 插件 6 项 = **80**，零重名，且远低于上下文截断上限）
- `~/.codex/skills`：独立保留 Codex 作图/美术技能，不计入编码 80 项

```powershell
@(
  "$env:USERPROFILE\.agents\skills",
  "$env:USERPROFILE\.copilot\skills",
  "$env:USERPROFILE\.claude\skills",
  "$env:USERPROFILE\.gemini\config\skills"
) | ForEach-Object {
  $cnt = if (Test-Path $_) { (Get-ChildItem $_ -Directory).Count } else { 0 }
  Write-Output ("{0,4}  {1}" -f $cnt, $_)
}

# 校验 Antigravity skills/ 与 plugins/ 无同名冲突（预期无输出）
$gSkills = (Get-ChildItem "$env:USERPROFILE\.gemini\config\skills" -Directory -ErrorAction SilentlyContinue).Name
$gPlugins = (Get-ChildItem "$env:USERPROFILE\.gemini\config\plugins\*\skills" -Directory -ErrorAction SilentlyContinue).Name
Compare-Object $gSkills $gPlugins -IncludeEqual -ExcludeDifferent
```

## 4. 精选 80 个 Skills 完整明细（按来源仓库登记）

### 4.1 `mattpocock/skills`（9 个）
`codebase-design`、`domain-modeling`、`grill-me`、`grilling`、`improve-codebase-architecture`、`pr`、`research`、`tdd`、`writing-for-agents`

### 4.2 `DietrichGebert/ponytail`（6 个）
`ponytail`、`ponytail-audit`、`ponytail-debt`、`ponytail-gain`、`ponytail-help`、`ponytail-review`（Claude Code 与 Antigravity 走原生插件目录，其余走 `skills/`）

### 4.3 `obra/superpowers`（9 个）
`dispatching-parallel-agents`、`executing-plans`、`finishing-a-development-branch`、`receiving-code-review`、`subagent-driven-development`、`systematic-debugging`、`using-git-worktrees`、`verification-before-completion`、`writing-plans`

### 4.4 `affaan-m/ECC`（31 个）
`continuous-learning-v2`、`conventional-commit-review`、`council`、`council-multi-model`、`cpp-coding-standards`、`cpp-testing`、`csharp-testing`、`database-migrations`、`docker-patterns`、`dotnet-patterns`、`gan-style-harness`、`golang-patterns`、`golang-testing`、`java-coding-standards`、`kubernetes-patterns`、`latency-critical-systems`、`leanrea`、`mysql-patterns`、`production-audit`、`python-patterns`、`python-testing`、`redis-patterns`、`santa-method`、`search-first`、`security-review`、`skill-stocktake`、`springboot-patterns`、`springboot-tdd`、`springboot-verification`、`strategic-compact`、`terminal-ops`

### 4.5 `anthropics/skills`（8 个）
`docx`、`frontend-design`、`mcp-builder`、`pdf`、`pptx`、`skill-creator`、`webapp-testing`、`xlsx`

### 4.6 `addyosmani/agent-skills`（6 个）
`code-review-and-quality`、`context-engineering`、`doubt-driven-development`、`observability-and-instrumentation`、`performance-optimization`、`spec-driven-development`

### 4.7 `wshobson/agents`（10 个）
`ai-debt-detector`、`async-python-patterns`、`go-concurrency-patterns`、`memory-safety-patterns`、`parallel-debugging`、`protocol-reverse-engineering`、`python-performance-optimization`、`sql-optimization-patterns`、`unity-ecs-patterns`、`uv-package-manager`

### 4.8 `Graphify-Labs/graphify`（1 个）
`graphify`（通过 `graphifyy` CLI 分发到 `~/.agents/skills/graphify`、`~/.claude/skills/graphify`、`~/.gemini/config/skills/graphify`、`~/.gemini/skills/graphify`、`~/.copilot/skills/graphify`）

## 5. 精简移出说明与单技能恢复

- **为什么移出其余 538 项**：
  1. **全局强拦截与跨仓调度冲突**：`using-superpowers`、`using-agent-skills`、`brainstorming`、`orch-*` 6 件套（后者强依赖未安装的 ECC 插件命令）。
  2. **同域重复变体**：次选的 TDD / Debug / Code Review / Security / Git / API / Python-testing 变体，防止多流程叠床架屋。
  3. **与本工作区技术栈无关的长尾**：医疗 HIPAA、DeFi/NFT、Perl/PHP/Ruby/Laravel/Rails、小语种本地化、法务合同、市场营销、预测市场等。
- **按需单技能恢复**：本机已将移出的 538 项与 `.skill-lock.json.bak` 完整备份至 `~/.agents/skills-archive-20261126/skills/`；如临时需要某一项，复制单个目录回目标 Agent 的 `skills/` 即可，切勿整批恢复。

---

## 6. 必装游戏开发专项 Skills（38 仓全量，来源于 `luyuan-cpp/gamedev-agent-skills-list`，2026-12-09 负责人强制）

> **一键安装脚本（全相对路径，换电脑直接跑）**：
> ```powershell
> pwsh -NoProfile -File scripts/install-gamedev-skills.ps1
> # 已克隆仅更新与重建三端同步：
> pwsh -NoProfile -File scripts/install-gamedev-skills.ps1 -UpdateExisting
> ```
> 脚本自动把全部 **38 个仓库** 浅克隆落盘至 `~/.agents/gamedev-skills-repos/`（超大演示仓自动稀疏检出仅拉取 SKILL/规则/文档，生成 `INDEX.json` 与 `CATALOG.md`），并将 **96 项核心高频游戏开发 Skill + 38 仓总路由 (`gamedev-skills-hub`)** 同步安装到 **Codex (`~/.codex/skills`)、Claude Code (`~/.claude/skills`)、Antigravity (`~/.gemini/config/skills`)、Copilot (`~/.copilot/skills`) 与 `~/.agents/skills`**，同时自动保持 Claude/Antigravity 原生 `ponytail` 插件零重名去重。

### 6.1 全部 38 个必装游戏开发仓库明细

| 分类 | 仓库 | 核心覆盖 |
|---|---|---|
| **一站式全流程 (5)** | `Donchitos/Claude-Code-Game-Studios` | 49 岗位 Agent + 78 工作流 Skill + 14 条分目录规则（Gameplay/Networking/UI/AI/Shader） |
| | `gamedev-skills/awesome-gamedev-agent-skills` | 79 细分 Skill + 智能路由（12 引擎 + 手感/UI/音频/相机/Shader/AI/类型模板） |
| | `htdt/godogen` | `engine-guide` + `asset-gen`（2D/3D/音频资产生成） |
| | `nexu-io/opengame` | 跨 20+ Agent 游戏模板与 3C/动画/美术 Skill |
| | `OpenDCAI/GameFactory-3A` | 3A 角色/场景/绑定/动作/VFX 全链路 QA 与生成 |
| **游戏 UI 专项 (5)** | `majidmanzarpour/threejs-game-skills` | 10 个 Three.js 游戏 UI/画面/VFX/移动端适配/QA Skill |
| | `guiguiyan930-source/game-ui-design-workflow` | 8 个中文游戏 UI 垂直工作流 Skill（PRD→规范→页生成→组件拆解→切图图集） |
| | `zimo-xiao-zheng/godot-ui-integration` | 设计稿转 Godot UI 与运行时视觉一致性比对 |
| | `winyunq/UnrealMotionGraphicsMCP` | UE5 UMG 界面与 HLSL 材质 MCP + Skill |
| | `nextlevelbuilder/ui-ux-pro-max-skill` | 通用 UI/UX 配色、排版层级与设计系统补强 |
| **场景与 3D 资产 (6)** | `arjun988/blender-skills` | 94 个 Blender 专家 Skill + `blender-director` |
| | `EL4CTEO/blender-skills` | 28 个 CI 验证 Blender 5.3 生产级 Skill |
| | `scenario-labs/skills` | 风格统一贴图/场景道具/音频/3D 资产与 DCC 管线 |
| | `achimala/dream-loop` | Blender + 生图 + Critic 多轮自检 3D 场景 |
| | `sixtysevenlf/dsh-blender-plugin` | GUI Blender 建模与事务回滚配方库 |
| | `viettranx/3dviz-pro-max` | 交互式 Three.js / Blender 3D 场景构建 |
| **角色/动画/特效 (7)** | `patch-gg/pixelfx` | 244 个代码驱动像素风游戏特效与编写 Skill |
| | `aldegad/sprite-gen` | 2D 角色精灵表与动画图集（分状态行/去底/切帧） |
| | `xikhar/pixelcore` | 分层动态光照像素风角色/动画/场景/UI |
| | `danielwh2/sprite-stacking` | 四视图像素角色转可旋转伪 3D 堆叠精灵 |
| | `GenielabsOpenSource/spine-animation-ai` | Spine 2D 角色骨骼自动绑定与动作生成 |
| | `with-pebbly/aseprite-ai-artist` | 直连 Aseprite 绘制像素角色与帧动画 |
| | `majidmanzarpour/blender-game-skills` | 概念图转可绑定 3D 游戏角色 |
| **客户端 & 引擎直连 (9)** | `IvanMurzak/Unity-MCP` | Unity Editor 直连 MCP + CLI + PlayMode 闭环测试 |
| | `Besty0728/Unity-Skills` | Unity 自动化 Skill 套件（权限分级/`dryRun`/失败回滚） |
| | `Unity-Technologies/skills` | **Unity 官方** 37 个生产级 Skill（WebGL 优化/SpriteAtlas/TMP/音频/UI/QA） |
| | `Unity-Technologies/unity-agent-plugin` | **Unity 官方** Agent 插件索引（`using-unity`） |
| | `EpicGames/unreal-engine-skills-for-claude-code-plugin` | **Epic 官方** UE5 MCP 与工具集 Skill |
| | `quodsoler/unreal-engine-skills` | 31 个 UE5 C++ 专项 Skill（GAS/Replication/多线程/UMG） |
| | `thedivergentai/Game-Dev-Agentic-Skills` | 184 个 Godot 4.7+ 与 Bevy ECS 玩法蓝图 Skill |
| | `jame581/GodotPrompter` | 70 个 Godot 4.x 架构与编码规范 Skill |
| | `op7418/guizang-game-skill` | 中文 3D 浏览器动作游戏端到端 Skill |
| **服务器与多人联机 (6)** | `FlameskyDexive/Legends-Of-Heroes` | ET 10（.NET 10 + Unity）双端实战与 YAML/AI Bridge Skill |
| | `ShrugYu/game-client-to-server-reverse` | 从 Unity/UE/Cocos 客户端反推协议并生成服务端 |
| | `HermeticOrmus/claude-code-game-development` | 跨引擎多人网络/游戏架构/性能/AI/特效插件 Skill |
| | `colyseus/skill` | Colyseus v0.18 房间制多人后端官方 Skill |
| | `sickn33/antigravity-awesome-skills` | 通用后端/工程超大索引（落盘 `CATALOG.md` 按需检索，**禁整仓盲装**） |
| | `alirezarezvani/claude-skills` | 工程与后端架构技能库（落盘 `engineering/` 按需检索） |

### 6.2 三端直装 96 项核心 GameDev Skills 汇总

- **聚合总路由与工作室规则（4）**：`gamedev-skills-hub`（38 仓总索引）、`claude-code-game-studios`（14 规则 + 49 岗位 + 78 技能）、`gamedev-router`、`unity-mcp`
- **跨引擎核心学科与玩法类型（19）**：`ai-behavior-trees-utility-ai`、`audio-design`、`camera-systems`、`create-game-assets`、`game-ai`、`game-feel`、`game-ui-ux`、`input-systems`、`level-design`、`physics-tuning`、`procedural-gen`、`save-systems`、`shader-programming`、`steam-publish`、`roguelike`、`card-game`、`tower-defense`、`rpg`、`create-vfx-effects`
- **Unity 官方与高星实战（24）**：`unity-animation`、`unity-build-pipeline`、`unity-csharp-scripting`、`unity-input-system`、`unity-navmesh`、`unity-physics`、`unity-scriptableobjects`、`unity-tilemap-2d`、`optimize-web`、`manage-sprite-atlas`、`optimize-text-mesh-pro`、`optimize-audio`、`route-audio-to-mixer-groups`、`craft-game-floors`、`create-ui`、`project-auditor-fixes`、`configure-2d-pixel-perfect`、`sprite-editor`、`implement-in-app-purchases`、`instrument-game-telemetry`、`build-multiplayer-game`、`using-unity`、`unity-skills`、`unity-yaml-editing`
- **Unreal Engine 5（14）**：`unreal-mcp`、`unreal-skill`、`ue-networking-replication`、`ue-gameplay-abilities`、`ue-actor-component-architecture`、`ue-async-threading`、`ue-ui-umg-slate`、`umg-mcp-authoring`、`umg-material-mcp`、`unreal-behavior-trees`、`unreal-cpp-gameplay`、`unreal-enhanced-input`、`unreal-niagara`、`unreal-packaging`
- **游戏 UI / 美术 / 动画 / 特效 / Web（25）**：`game-ui-workflow`、`game-ui-product-design`、`game-ui-specification`、`game-ui-page-generator`、`game-ui-extension`、`game-ui-component-breakdown`、`game-ui-sprite-sheet-splitter`、`game-ui-asset-pipeline`、`ui-ux-pro-max`、`godot-ui-integration`、`asset-gen`、`engine-guide`、`pixelfx`、`sprite-gen`、`pixelcore`、`sprite-stacking`、`spine-animation-ai`、`blender-image-to-3d`、`dream-loop`、`blender-modeling`、`3dviz-pro-max`、`guizang-game-skill`、`threejs-game-director`、`threejs-aaa-vfx-builder`、`threejs-qa-release`
- **多人联机与工作室质量门禁（10）**：`multiplayer-networking`、`game-arch-patterns`、`game-perf-patterns`、`game-client-to-server-reverse`、`colyseus-multiplayer`、`gamedev-balance-check`、`gamedev-perf-profile`、`gamedev-security-audit`、`gamedev-soak-test`、`gamedev-launch-checklist`
