# 《五行奇谈》（MMORPG）90 分成品标杆总控改造蓝图（2026-12-10）

> **核心前提**：《五行奇谈》全栈核心代码逻辑（`mmorpg-client` + `xuanming-server-mmo-cpp` + `xuanming-server-mmo` + `xuanming-server-mmo-python`）及图仓原画底材均已具备。
> **唯一目标**：严格按 [game-production-quality-gates.md](../rules/game-production-quality-gates.md) 四大品质门禁，将《五行奇谈》从“60 分功能跑通版”打穿至**「90 分商业级成品标杆」**，再将成熟体系复制到其余在研游戏。
> **红线铁律**：严守零光污染（明亮柔和、文字与角色清晰可辨）、7 张 UI 标准参照（帮会原图为首要标准，永久禁用 `lunjian-ui-v1` 与 `season-team-tournament-v2/previews/07-components.png`）、反「像上班」与零 P2W / 零拒审红线；严禁覆盖既有未提交 WIP；严禁擅自 `git push`。

---

## 一、现状体检（实测证据）

| 维度 | 已有高分底材（优势） | 导致“不像成品”的致命缺口（本次必拔除） |
|---|---|---|
| **① UI 品质** | 图仓 7 张 95 分道家 Q 版手绘标杆母图（帮会/邮件/组队/江湖战书 4 张）及 `qdao_ui_redesign_v5` 登录/选角母图、楷书字体 `LXGWWenKaiLite` / `SimKai` | `ui-fidelity-progress.json` 明确记录 `allUiComplete=false`、`strictPreviewMatchComplete=false`；主城 HUD 预览仅有右侧 3 枚孤立按钮，缺完整商业级主城 HUD 布局；旧预览残留“每日签到/帮会捐献”旧文案；客户端 `Assets/Resources/UI` 混杂多代素材，缺逐页实机截屏 1:1 验收 |
| **② 场景与地图** | 图仓 `handoffs/map-checkpoints-20261203/MAPS.md` 已沉淀 19+ 张 HD4x/HD16x 高清地图 + `qdao_battle_arena_forest_bridge` 95 分战斗背景 + 线性跟镜与无发虚盒滤规范 | 客户端 `Assets/Resources/World` 仅含 `QdaoMaps20261102` 与 `Tianyong`，与最新 19+ 张 HD4x/HD16x 地图存在接入对账断层；`Assets/Resources/Shaders` 为空，缺三层明度/饱和度分离、柔和脚底投影、克制边缘光与环境微动氛围（严禁光污染） |
| **③ 角色、手感、特效与音频** | 12 月最新 2D 骨骼角色/怪物/宠物/坐骑资产（`p3-style5-style6`、`legacy-p2`、`style5-mounts`、`four-classics`）及 `Qdao2DSkeletalActorController` | **音频资产为 0**（整个 `Assets/` 下无任何 `.wav/.ogg/.mp3/.mixer`，仅 `CityCelebrationAudio.cs` 程序发声）；`Assets/Resources/Battle/Fx` 仅 6 张技能条带图（仅覆盖 3 个技能）；缺动作 4 段节奏（前摇/爆发/30-60ms Hit-stop/收招）、0.08s 受击白闪、击退、`trauma^2` 微震与 `AudioMixer` 四总线 Ducking |
| **④ 策划与数值** | `xuanming-server-mmo-cpp/data/` 已有完整 84 张 `.xlsx` 数值配表（职业/技能/Buff/怪物/装备/宠物/帮战/排位/商店/游历通行证） | **缺少可复现的 Python 5,000–10,000 局蒙特卡洛数值仿真**验证 TTK、主流五行流派胜率差（目标 ≤ 8%）、经济产出消耗通胀与无脑退化策略；需逐表核查 `ActivityVitalityRule.xlsx`、`GuildDonate.xlsx` 等是否彻底清理残留“上班打卡”机制 |

---

## 二、4 路并行新窗口攻坚矩阵（严格文件写边界隔离，零冲突）

| 窗口 | 攻坚门禁 | 严格可写边界（严禁越界） | 核心必交产物与过关证据 |
|---|---|---|---|
| **窗口 1：UI 90 分标杆** | 门禁一（UI 1:1 保真 + 完整主城 HUD + 字体安全区） | `mmorpg-client/Assets/Scripts/UI/`（不含 `BattleFx/BattleScreenFx`）、`Assets/Resources/UI/`、`mmorpg-client/Docs/ui-benchmark-20261210.md` | 1. 统一 UI 视觉契约 & 全页面保真差距矩阵（核对 7 张标准参照 + 标记旧文案清理项）；2. 补齐主城 HUD 商业布局/对齐/安全区与 UI 缓动动效；3. 若需 Codex 出新主城 HUD 母图，按图仓 `UI_FUNCTION_BRIEF_CONTRACT.md` 产出纯功能可复制清单；4. Unity 编译/EditMode UI 测试 + 截屏对照报告 |
| **窗口 2：场景与地图 90 分标杆** | 门禁二（19+ 高清地图对账 + 三层明暗分离 + 柔和氛围） | `mmorpg-client/Assets/Scripts/World/CurrentMaps/`、`Assets/Scripts/World/Occlusion/`、`Assets/Resources/World/Shaders/`、`mmorpg-client/Docs/scene-map-benchmark-20261210.md` | 1. 图仓 19+ 张 HD4x/HD16x 地图 vs 客户端 `Resources/World` 逐图对账清单与清晰度/线性跟镜核查；2. 落实地面/角色/前景三层明暗分离、角色脚底柔和椭圆阴影、克制环境微动（飘尘/云影/水波，**严格禁止光污染**）；3. Unity 编译验证 + `visual-scorecard` 评分落盘 |
| **窗口 3：角色手感、五行 VFX 与音频 90 分标杆** | 门禁三（音频 0→1 + 动作 4 段节奏 + 受击闭环 + 五行 VFX） | `mmorpg-client/Assets/Scripts/World/Qdao2D*.cs`、`SkillFx.cs`、`CityCelebrationAudio.cs`、`Assets/Scripts/UI/Ugui/Battle/BattleFx.cs`、`BattleScreenFx.cs`、`Assets/Resources/Audio/`、`Assets/Resources/Battle/`、`mmorpg-client/Docs/character-feel-audio-benchmark-20261210.md` | 1. 建立成品级音频架构（国风 BGM/UI/战斗/受击/升级/胜利音频资产 + `AudioMixer` 四总线 + 分贝对数滑块 + 3–5% 随机音高 + 大招 BGM Ducking）；2. 落地动作 4 段节奏（前摇/挤压拉伸/30–60ms Hit-stop/收招）+ 0.08s 克制白闪/击退/`trauma^2` 微震/弹跳伤害跳字；3. 核对 12 月最新 2D 骨骼入库与五行 VFX 缺口并补齐，通过 Unity 编译与战斗特效单测 |
| **窗口 4：策划与 Python 万局数值仿真 90 分标杆** | 门禁四（84 张配表万局蒙特卡洛仿真 + 反上班合规清查） | `xuanming-server-mmo-cpp/tools/balance_sim/`、`xuanming-server-mmo-cpp/docs/planning/balance-simulation-90pt-report-20261210.md`（不触碰客户端） | 1. 编写可复现 Python 仿真脚本直读真实 84 张 `.xlsx` 跑 10,000 局（职业五行胜率/DPS、1–100 级升级与 TTK 曲线、装备/宠物战力膨胀、货币产出消耗）；2. 逐表审计反「像上班」与零 P2W 残留项；3. 落盘“表名+ID+实测问题+精准调表建议”报告并附仿真原始汇总数据 |

---

## 三、总控验收与向其余 11 款游戏复制规则

1. **禁止纸面验收**：4 个窗口任一交付若缺少真实编译/单测输出、截屏对比、评分卡或万局仿真统计数据，一律打回重做。
2. **代码安全守则**：每个窗口开工前先执行 `git status -sb`，严禁回退或覆盖既有 WIP；严禁未经负责人明确授权执行 `git push`。
3. **标杆复用**：《五行奇谈》4 大门禁全部通过负责人实机/报告验收后，直接把沉淀的视觉契约模板、三层明暗 Shader、`GameFeel/AudioMixer` 通用模块与 Python 仿真脚手架复用到其余 11 款游戏。
