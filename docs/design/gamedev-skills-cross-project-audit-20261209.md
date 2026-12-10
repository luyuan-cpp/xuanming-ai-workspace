# 全项目游戏开发 Agent Skills 落地安装与 14 款在研游戏对照优化报告（2026-12-09）

> **权威技能源**：`https://github.com/luyuan-cpp/gamedev-agent-skills-list`（38 个仓库）  
> **覆盖平台**：Codex (`~/.codex/skills`) · Claude Code (`~/.claude/skills`) · Antigravity (`~/.gemini/config/skills`) · Copilot (`~/.copilot/skills`) · `~/.agents/skills`  
> **覆盖游戏**：Antigravity 全部 14 个在研游戏项目（MMORPG 4 仓、Pandora、一符镇万妖、灵海仙渔、一炁当千、道友请出牌、葫里乾坤、灵符对弈、灵葫大作战、云间城纪、云途万里、QQ 堂 Unity、天工仙阵、灵葫大作战 Web）

---

## 一、需求分析与设计分析

### 1.1 核心需求
1. 安装 `luyuan-cpp/gamedev-agent-skills-list` 列举的全部 38 个游戏开发 Agent Skill 仓库，并纳入团队必装清单，让 **Codex / Claude Code / Antigravity** 三端统一可用；
2. 逐项对照新装游戏开发 Skill 规范，横向体检本机所有 Antigravity 在研游戏项目；
3. 对零破坏、无 WIP 冲突的高价值问题当场落地代码/工程优化并跑通真实测试验证，对存在 WIP 改动或涉及大范围美术/引擎配置的项给出清晰可执行优化路线。

### 1.2 架构与思想分析：为什么采用「两层防截断安装架构」
直接对全部 38 仓做平铺盲装会导致严重工程故障：
- `sickn33/antigravity-awesome-skills` 含 10,861 个 `SKILL.md`、`nexu-io/opengame` 含 442 个模板、`arjun988/blender-skills` + Godot 两仓等合计超 12,900 个文件，直接展开会瞬间撑爆 Antigravity / Claude Code / Codex 的系统提示词预算，把 `ponytail`、`graphify`、`verification-before-completion` 全部挤出可见上下文；
- 上游各仓库的 `SKILL.md` frontmatter 格式极不统一（含 CRLF、多行 `|`/`>-`、超长 `description`、Claude 专属 `allowed-tools` / `!bash` hooks 占位行），容易触发 Antigravity `invalid frontmatter format` 报错。

因此采用 **「全量落盘 + 96 项核心三端直装 + 超级路由 + 严格 Frontmatter 归一化」** 设计：
1. **全量仓层（`~/.agents/gamedev-skills-repos/`）**：全部 **38/38** 仓库浅克隆落盘（超大演示仓用 `--depth 1 --filter=blob:none --sparse` 仅拉取 SKILL/规则/文档，节省 >3 GB 冗余二进制），自动生成 `INDEX.json` 与 `CATALOG.md`；
2. **三端直装层**：精选覆盖 Unity / UE5 / WebGL-H5 / 游戏 UI / 2D-3D 美术动画特效 / 联机网络 / 手感相机音频 / QA 压测的 **96 项核心高频 Skill**（含 `gamedev-skills-hub` 38 仓总路由、`claude-code-game-studios` 14 规则+49 岗位入口、`unity-mcp` 入口），统一经 `normalize_skill_md()` 规范为严格 UTF-8 无 BOM + LF + 单行 JSON 转义 `description`（≤160 字符）+ 原子写入（`.tmp` → `os.replace`），并自动对 Claude/Antigravity 原生 `ponytail` 插件去重；
3. **可换机复现**：全相对路径脚本已固化为 [scripts/install-gamedev-skills.ps1](../../scripts/install-gamedev-skills.ps1)，并同步写入 [docs/rules/required-skills.md](../rules/required-skills.md) 与总仓 [AGENTS.md](../../AGENTS.md)。

---

## 二、漏洞与短板分析（对照 38 仓 GameDev Skills 横向体检 14 款在研游戏）

对照 `Donchitos/Claude-Code-Game-Studios`（`network-code.md` / `security-engineer.md` / `unity-specialist.md`）、`Unity-Technologies/skills`（`optimize-web` / `manage-sprite-atlas` / `optimize-text-mesh-pro` / `optimize-audio` / `craft-game-floors`）与 `gamedev-skills/awesome-gamedev-agent-skills`（`unity-csharp-scripting` / `unity-build-pipeline` / `camera-systems` / `game-feel` / `game-ui-ux` / `audio-design`），共检出 **7 大跨项目共性缺陷**：

| 序号 | 对应 Skill 规范 | 严重度 | 检出范围与具体根因 | 处理状态 |
|---:|---|---|---|---|
| **F1** | `Donchitos/network-code.md` + `security-engineer.md` | **CRITICAL** | **浮点输入 `Inf→NaN` 投毒风险**：`yifuzhenwanyao-battle-server/internal/sim/room.go` 处理 `case "input"` 未拦截 `math.IsNaN`/`math.IsInf`，恶意客户端发超大浮点溢出 `float32` 为 `+Inf` 后 `Inf/Inf = NaN` 会污染坐标并导致 `json.Marshal` 失败阻断全房广播。 | **已当场修复并补单测** |
| **F2** | `Donchitos/network-code.md` + `security-engineer.md` | **HIGH** | **HTTP 请求体无上限 / 缺少 Slowloris 超时**：6 个 Go 战斗服直接 `json.NewDecoder(r.Body)` 未套 `http.MaxBytesReader`，2 个 Go 战斗服缺少 `http.Server.ReadHeaderTimeout/IdleTimeout`（`buyu`、`linghudazhuozhan`）。 | **全部 6/6 Go 战斗服已修复并过单测**（`DaoSurvivors`、`buyu`、`linghudazhuozhan`、`OpenSC2K`、`doudizhu/server-ddz`、`huluqiankun/server-battle`） |
| **F3** | `unity-build-pipeline` + `optimize-web` | **HIGH** | **8 款跨平台 Unity 客户端缺失 `Assets/link.xml`**：IL2CPP / WebGL 发布高裁剪模式下 `JsonUtility` DTO 与 `.jslib` `[MonoPInvokeCallback]` 回调易被静默裁剪导致真机/小游戏崩溃或反序列化全空。 | **已全部补齐 8 份精确 `link.xml` + `.meta`** |
| **F4** | `camera-systems` + `game-feel` | **MEDIUM** | **相机硬切/帧率相关 Lerp 与震动基座互搏**：`yifuzhenwanyao` 仅在 20Hz 快照到来时硬切相机位置（高刷屏明显卡顿且缺震动反馈）；`DaoSurvivors` 使用帧率相关的 `Clamp01(dt*18f)` 且把震动直接写回 `mainCamera.transform.position` 导致次帧 `Lerp` 与震动互搏偏移。 | **已全部升级修复**（指数平滑 `1 - exp(-rate*dt)` + 独立 `trauma^2` 非缩放时间衰减 + 瞬移防甩尾） |
| **F5** | `game-ui-ux` | **MEDIUM** | **`LingfuSafeAreaFitter` 窗口缩放漏刷**：`lingfuduiyi/client` 仅比较 `Screen.safeArea != _lastSafe`，未比较 `Screen.width/height` 且在 `Screen.width <= 0` 前误缓存 `_lastSafe`。 | **已当场修复** |
| **F6** | `unity-csharp-scripting`（`check_unity_project.py`） | **HIGH** | **`F:\game\opentdd\client\Assets\ArtImported` 存在 1,898 个全零字节（`0x00`）损坏的未跟踪 `.meta` 文件**；`yifuzhenwanyao` 实测 Unity 7000 编译暴露历史 `CS0165` 未赋值局部变量 `trialMins`；`buyu` 的 `BuyuClippedBar` 与文件名不匹配；另 `mmorpg-client` 有 1 处 `YuexiBayPreview.unity` Missing Script 与 18 处 Android 插件缺 `.meta`。 | **已修复 3 项**：清理 `opentdd` 全部 1,898 个全零损坏 `.meta`（`errors: 1898→0`）、修复 `yifuzhenwanyao` `CS0165`（Unity 7000 编译 0 错误）、将 `buyu` 的 `BuyuClippedBar` 独立拆分至 `BuyuClippedBar.cs`；`mmorpg-client` 有 527 处活跃 WIP 暂不碰撞 |
| **F7** | `optimize-web` + `manage-sprite-atlas` + `audio-design` | **MEDIUM** | ① 5 款实时多人 Unity 游戏的 `ProjectSettings.asset` 中 `runInBackground=0`（WebGL 浏览器切后台易断线）；② 全部 12 款 Unity 游戏 `SpriteAtlas = 0`；③ 7 款游戏动态创建 `AudioSource` 未接入 `AudioMixerGroup`。 | **已修复全部 5 款多人 Unity 游戏的 `runInBackground: 0→1`**（`buyu`/`doudizhu`/`lingfuduiyi`/`linghudazhuozhan`/`tiangongxianzhen`）；`SpriteAtlas V2` 与 `AudioMixer` 留作中长期性能迭代 |

---

## 三、全部 14 个在研游戏项目逐项体检与优化矩阵

| 项目 | 仓库路径 | 技术栈 | 本次已落地优化 | 验证结果 | 后续高价值优化建议（按 Skill） |
|---|---|---|---|---|---|
| **一符镇万妖** | `F:\work\xuanming-ai-workspace\yifuzhenwanyao` | Unity 7 + Go 战斗/平台服 | ① `room.go` 输入 `IsNaN/IsInf` 守卫 + 单测；② `YifuMultiplayerGameController.cs` 指数相机跟踪 + `trauma^2` 震动 + 修复历史 `CS0165 (trialMins)` 编译错误；③ 补齐 `Assets/link.xml` + `.meta` | `go vet`/`go test` PASS；`run_e2e_fullstack.py` 100% PASS；**Unity 7000 批处理编译 `ExitCode=0, CS_Errors=0`** | 引入 `SpriteAtlas V2` 预构建合批；接入 `AudioMixer` 与打击音效音高随机化 |
| **一炁当千** (`DaoSurvivors`) | `F:\game\DaoSurvivors` | Unity 7 + Go 战斗/平台服 | ① `http_control.go` 接入 `MaxBytesReader(1MiB)`；② `BattleWorldPresenter.cs` 帧率无关指数平滑 + 独立 `_cameraBasePos` 与 `trauma^2` 震动 | `go test -count=1 ./...` PASS；**Unity 7000 批处理编译 `ExitCode=0, CS_Errors=0`** | 补齐 9 张 `fair-shop` 新图 `.meta`；接入 `SpriteAtlas V2` |
| **灵海仙渔** (`buyu`) | `F:\game\buyu` | Unity 7 + Go 捕鱼/平台服 | ① `server.go` 全量 34 路由接入 `MaxBytesReader(1MiB)` + `ReadHeaderTimeout/IdleTimeout`；② 补齐 `Assets/link.xml` + `runInBackground=1`；③ 拆分 `BuyuClippedBar.cs` | `go test -count=1 ./...` PASS；**Unity 7000 批处理编译 `ExitCode=0, CS_Errors=0`** | `AudioSource` 接入 `AudioMixer`；按需评估 `SpriteAtlas V2` |
| **灵葫大作战** | `F:\game\linghudazhuozhan` | Unity 7 + Go 战斗/平台服 | ① `cmd/lh-battle/main.go` 升级带 `ReadHeaderTimeout/IdleTimeout` 的 `http.Server`；② 补齐 `Assets/link.xml` + `runInBackground=1` | `go test -count=1 ./...` PASS；`check_unity_project` 0 err | 补齐 3 个新建脚本 `.meta`；`AudioSource` 接入 `AudioMixer` |
| **云间城纪** (`OpenSC2K`) | `F:\game\OpenSC2K` | Unity 7 + Go 守城/平台服 | ① `http_server.go` 接入 `MaxBytesReader(1MiB)`；② 补齐 `Assets/link.xml` + `.meta` | `go test -count=1 ./...` PASS；`check_unity_project` 0 err | 正式 CDN 发布时切 Brotli/Gzip 压缩并关闭 DecompressionFallback；`AudioSource` 接入 `AudioMixer` |
| **灵符对弈** | `F:\game\lingfuduiyi` | Unity 7 + Go 战斗/平台服 | ① `LingfuSafeAreaFitter.cs` 补齐分辨率变更检测与 `<=0` 守卫；② 补齐 `Assets/link.xml` + `runInBackground=1` | `check_unity_project` 0 err；**Unity 7000 批处理编译 `ExitCode=0, CS_Errors=0`** | `AudioSource` 接入 `AudioMixer` |
| **道友请出牌** (`doudizhu`) | `F:\game\doudizhu` | Unity 7 + Go 斗地主/平台服 | ① `server-ddz` `withCORS` 统一接入 `MaxBytesReader(1MiB)`；② 补齐 `Assets/link.xml`（保留 `DoudizhuClient`）+ `runInBackground=1` | `go test -count=1 ./...` 6/6 包 PASS；`check_unity_project` 0 err | 补齐 7 处 `StreamingAssets` `.meta`；正式 CDN 关 DecompressionFallback |
| **天工仙阵** | `F:\game\tiangongxianzhen` | Unity 7 + Go 战斗/平台服 | 补齐 `Assets/link.xml` + `runInBackground=1` | `check_unity_project` 0 err | 按 `tower-defense` Skill 复核波次经济与寻路批处理 |
| **QQ 堂 Unity** | `F:\game\qqtang-unity` | Unity + Go/UDP | 补齐 `Assets/link.xml`（保留 `Qqtang.Core`/`Qqtang.Unity`）+ `.meta` | `check_unity_project` 0 err | 如未来上小游戏，隔离 `QqtangSessionClient.cs` 原生 Socket |
| **葫里乾坤** | `F:\game\huluqiankun` | Unity 7 + Go 战斗/平台服 | `server-battle` `corsMiddleware` 统一接入 `MaxBytesReader(1MiB)`（客户端已有 `link.xml` 与 `runInBackground=1`） | `go test -count=1 ./...` PASS；`check_unity_project` 0 err | 接入 `SpriteAtlas V2` |
| **云途万里** (`opentdd`) | `F:\game\opentdd` | Unity 7 + Battle/Platform | **已安全清理 `Assets/ArtImported` 下全部 1,898 个未跟踪全零字节损坏 `.meta`** | `check_unity_project` `errors: 1898 → 0` (`rc=0`) | 下次打开 Unity Editor 自动为 `ArtImported` 生成合法 `.meta` |
| **MMORPG 4 仓** | `F:\work\xuanming-ai-workspace\{mmorpg-client,xuanming-server-mmo*}` | Unity + C++/Go/Java/Python | **4 仓均有大量活跃 WIP 未提交改动（527/1003/72/16），严格零触碰** | `check_unity_project` 检出 1 处 `YuexiBayPreview.unity` Missing Script、18 处 Android `.meta` 缺失、缺 `link.xml` | WIP 稳定后：① 补 `Assets/link.xml` 与 Androidlib `.meta`；② 修复 `YuexiBayPreview.unity` 丢失脚本；③ 按 `optimize-text-mesh-pro` / `manage-sprite-atlas` 优化小游戏首包与 CJK SDF |
| **Pandora** | `F:\work\xuanming-ai-workspace\xuanming-server` | Go 14 微服务 + UE 5.8 DS | HTTP/gRPC 已按 Kratos 与 `CLAUDE.md` 高标准治理（0 处裸 `json.NewDecoder(r.Body)`），无需冗余改动 | 全仓扫描无新增高危项 | UE 5.8 侧（独立仓）开发可直接调用新装 `ue-networking-replication`、`ue-gameplay-abilities`、`ue-async-threading`、`umg-mcp-authoring` |
| **灵葫大作战 Web** | `E:\work\qqtang-daoist-remake` | Node / TS / H5 | 有 99 个活跃 WIP 改动，未触碰 | 结构体检完成 | 后续 H5 画面/VFX/QA 可直接复用新装 `threejs-qa-release`、`game-feel`、`game-ui-ux` |

---

## 四、步骤分析与执行验证回执

1. **Skills 38 仓全量落盘与三端校验**：
   - `~/.agents/gamedev-skills-repos/`：`38/38` 仓库完整落盘，`nul_md = 0`，索引 `INDEX.json` / `CATALOG.md` 已生成；
   - 同步脚本 [scripts/install-gamedev-skills.ps1](../../scripts/install-gamedev-skills.ps1) 执行通过，`96` 项核心 GameDev Skill + 38 仓总路由同步覆盖全部 5 个目录，全量 YAML Frontmatter 校验 **0 错误**：
     - `~/.agents/skills`：220 SKILL.md，errors=0
     - `~/.codex/skills`：169 SKILL.md，errors=0
     - `~/.claude/skills`：212 SKILL.md，errors=0
     - `~/.gemini/config/skills`：210 SKILL.md，errors=0（与原生 `ponytail`/`figma` 插件 0 重名冲突）
     - `~/.copilot/skills`：176 SKILL.md，errors=0
2. **Go 战斗服全量单测实跑（Go 1.26.11 工具链，7/7 全绿）**：
   - `yifuzhenwanyao-battle-server`：`go vet ./...` + `go test -count=1 ./...`（含新增 `TestInputRejectsNonFiniteVector`）**PASS** + 全栈 `python scripts/run_e2e_fullstack.py` **100% PASS**
   - `DaoSurvivors/server-battle`：`go test -count=1 ./...` **PASS**
   - `buyu/buyu-fishing-server`：`go test -count=1 ./...` **PASS**
   - `linghudazhuozhan/server-battle`：`go test -count=1 ./...` **PASS**
   - `OpenSC2K/battle`：`go test -count=1 ./...` **PASS**
   - `doudizhu/server-ddz`：`go test -count=1 ./...`（全部 6 个包）**PASS**
   - `huluqiankun/server-battle`：`go test -count=1 ./...` **PASS**
3. **Unity 7000.0.0a22 真编辑器批处理编译 & 工程健康门禁**：
   - 全部 4 个修改了 C# 源码的 Unity 项目均通过 `E:\u3d\7000.0.0a22\Editor\Unity.exe -batchmode -quit -nographics` 真编译验收，**`ExitCode=0, CS_Errors=0`**：`yifuzhenwanyao-client`（顺手抓出并修复 1 个历史 `CS0165` 编译错误）、`DaoSurvivors/client`、`lingfuduiyi/client`、`buyu/buyu-client`；
   - 全部 10 个受检 Unity 客户端（含清理 1,898 个全零损坏 `.meta` 后的 `opentdd/client`）通过 `check_unity_project.py`：`rc=0`、`errors=0`。
4. **未执行项（等负责人确认）**：
   - 本机 `C:\Program Files\Go` 需管理员权限修复/重装（推荐：`winget install --id GoLang.Go --force` 或从官网重装覆盖 `C:\Program Files\Go`）；
   - `mmorpg-client`（527 处 WIP）与 `qqtang-daoist-remake`（99 处 WIP）未触碰；所有仓库均未擅自 `git commit` / `git push`。
