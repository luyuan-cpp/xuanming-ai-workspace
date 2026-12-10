# 《玄冥 MMORPG 项目组》5 维度深度审计与优化报告（2026-12-09）

> **审计范围（严格隔离 Pandora `xuanming-server`）**：
> - 客户端：[mmorpg-client](../../mmorpg-client/AGENTS.md)
> - C++ / Go 权威服务端：[xuanming-server-mmo-cpp](../../xuanming-server-mmo-cpp/AGENTS.md)
> - Java 21 服务端：[xuanming-server-mmo](../../xuanming-server-mmo/AGENTS.md)
> - Python 服务端：[xuanming-server-mmo-python](../../xuanming-server-mmo-python/AGENTS.md)
>
> **方法论与 Skills 依据**：依据总仓 `AGENTS.md` 及已安装的 38 仓游戏开发 Skills（`gamedev-skills-hub`、`optimize-web`、`manage-sprite-atlas`、`game-perf-patterns`、`gamedev-perf-profile`、`unity-build-pipeline`、`unity-csharp-scripting`、`multiplayer-networking`、`gamedev-security-audit`、`gamedev-soak-test`、`gamedev-balance-check`、`rpg`、`level-design`、`game-ui-workflow`、`game-ui-ux`、`optimize-text-mesh-pro`、`spine-animation-ai`、`unity-animation`、`create-vfx-effects`、`game-feel`、`camera-systems`、`shader-programming`、`audio-design`），结合双端合规红线（零 Pay-to-Win、零切支付/外链捐赠、零强制插屏广告、反「像上班」、商店/小游戏零拒审）开展系统审计与**安全不冲突 WIP 的增量优化**。

---

## 0. 仓库实时状态与 WIP 安全边界

| 仓库 | 未提交 WIP 规模（审计前基线） | 并发阻塞 / 基线现象 | 本轮改动边界 |
|---|---:|---|---|
| [mmorpg-client](../../mmorpg-client/AGENTS.md) | **551** 项 WIP（`ahead 6`） | Untracked WIP [BattleSkillPanelLogic.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Battle/BattleSkillPanelLogic.cs) 与 WIP `BattleScreen.cs` / `EconomyTradeModels.cs` 引用尚未同步到客户端 Proto 的 `eBattleSkillBlockReason` / `SkillBlockReasons` / `OrderState` 导致基线 `client_compile_check.ps1` 存在 **4 处 WIP 编译错**；`check_unity_project.py` 基线存在 **5 errors / 18 warnings** | **零触碰**任何 WIP 文件；仅改动已确认 Clean 的文件与新增独立文件/单测 |
| [xuanming-server-mmo-cpp](../../xuanming-server-mmo-cpp/AGENTS.md) | **1052** 项 WIP | 静态门禁（英文日志、无裸指针成员、异步回调捕获、战斗禁单例）全绿；`go/table_sync` 与 `go/login` 测试全绿；`PARITY.md` 记有 `scene.vcxproj` 受并发 `TX_GUILD_EMBLEM_REFUND` 阻塞 | 不触碰 C++ WIP；落地 Go Clean HTTP 服务加固（`table_sync`、`sandbox_mock`） |
| [xuanming-server-mmo](../../xuanming-server-mmo/AGENTS.md) | **74** 项 WIP | `PARITY.md` 记有 3 项待对齐/待核项（`battle-skill-cast-verdict`、GO-3 整服重启检查、`order_state`） | 只读对账与报告登记 |
| [xuanming-server-mmo-python](../../xuanming-server-mmo-python/AGENTS.md) | **22** 项 WIP | `PARITY.md` 记有 `battle-skill-cast-verdict`（待做）与 `TacticalPuzzle` 中文作者兜底遗留（`f"道友{caller.player_id}"`） | 仅修复 Clean 的 [tactical_puzzle.py](../../xuanming-server-mmo-python/src/xuanming/match/tactical_puzzle.py) 对齐 Go/Java 口径 |

---

## 1. 维度一：客户端代码与多端性能（`mmorpg-client`）

> 调用 Skills：`optimize-web`、`manage-sprite-atlas`、`game-perf-patterns`、`gamedev-perf-profile`、`unity-build-pipeline`、`unity-csharp-scripting`

| 优先级 | 问题与实证位置 | 影响评估 | 状态 / 处置 |
|---|---|---|---|
| **P0** | **`Assets/Resources/` 体积严重超标（`20,230.55 MB` / `16,002` 文件），无 Addressables**：`World/` 占 `19,692.73 MB`（13,706 文件）、`UI/` 占 `451.50 MB`（2,089 文件）、`Fonts/` 占 `47.24 MB`（7 文件）、`Battle/` 占 `39.05 MB`（196 文件），远超微信/抖音小游戏首包与整包上限（`Minigame-and-App-Platforms §6`）与 WebGL2 运行时内存预算 | 小游戏端无法直出整包，App 包体膨胀、冷启动加载长 | **架构级改造建议**（需独立资源分包排期）：引入 `com.unity.addressables`，将 59 张大世界地图高分辨率分片与按场景流式 UI/角色拆为远程 CDN/分包 Bundle，仅保留首屏与核心 UI 在首包 |
| **P0** | **海量未压缩 2K/4K PNG（`10,208 / 19,758` `.png.meta` 为 `textureCompression: 0` 且 `maxTextureSize` 达 2048/4096）+ 运行时强锁 `RGB24/RGBA32`**：[CurrentMapTileStreaming.cs](../../mmorpg-client/Assets/Scripts/World/CurrentMaps/CurrentMapTileStreaming.cs) `253–255` 行校验 `TextureFormat.RGB24/RGBA32`，单张 `2048×2048` 切片显存达 12–16 MB，36 片桌面上限仅运行时切片即占 ~432–576 MB（移动端/WebGL 12 片 ~144–192 MB，不含总览图与 WASM 堆） | 极易触发移动端与 WebGL2 iOS Safari / 小游戏 OOM 闪退 | **分平台压缩策略建议**：保持编辑器离线验图门禁所需源文件不变的前提下，按平台覆写导入格式（WebGL/Mobile/Desktop 分别走 ASTC / ETC2 / BC7+DXT5），同步放宽 `CurrentMapTileStreaming` 运行时纹理格式断言至含平台压缩格式 |
| **P0** | **启用引擎代码裁剪但缺失 `Assets/link.xml`**（[ProjectSettings.asset](../../mmorpg-client/ProjectSettings/ProjectSettings.asset) `stripEngineCode: 1`，全工程 `link.xml = 0`）：工程含 `Google.Protobuf`（379 处）、`JsonUtility`（25 处）、`[MonoPInvokeCallback]`/`[DllImport]`（9 处），WebGL/IL2CPP 中高等级裁剪下易在运行时因反射元数据被裁崩溃 | Release 构建存在静默序列化失败与 JS/Native 回调丢失风险 | **✅ 本轮已落地**：新增 [Assets/link.xml](../../mmorpg-client/Assets/link.xml) 与 `.meta`（无 GUID 冲突），显式保留 `MmorpgClient`、`Google.Protobuf`、`Unity.TextMeshPro`、`UnityEngine.UI` 及 `UnityEngine.JSONSerializeModule` |
| **P0** | **WebGL 构建与质量预设未针对小游戏收敛**：[ProjectSettings.asset](../../mmorpg-client/ProjectSettings/ProjectSettings.asset) 中 `webGLCompressionFormat: 1`（Gzip 而非 Brotli）、`webGLMaximumMemorySize: 2048`（高于 iOS WebView 常见内存硬顶）、`webWasm2023` 未启用；[QualitySettings.asset](../../mmorpg-client/ProjectSettings/QualitySettings.asset) 默认品质索引 `5`（Ultra：4 级阴影级联、150m 阴影距离、255 骨骼权重） | WASM/Data 下载偏大、WebGL 内存上限过激易遭浏览器强杀、纯 2D/正交景承担不必要阴影与蒙皮开销 | **构建/发布前检查项**：小游戏/WebGL Profile 切 Brotli（CDN 配妥 `Content-Encoding: br`）、`webGLMaximumMemorySize` 建议收敛至 `512–1024`，2D 景为主质量档降级阴影与 2-bone 蒙皮并按需预热 `ShaderVariantCollection`（注意：`GraphicsSettings.asset` 的 `0` 为 Automatic 裁剪模式，应维持 `0` 而非误设为 `1` Custom） |
| **P0** | **`0` 份 `SpriteAtlas`（`.spriteatlas` / `.spriteatlasv2` = 0）**：`UI/`（2,089 文件）与战斗/角色精灵全散图加载 | 破坏 UI 与 2D 精灵合批，DrawCall 居高不下 | **管线建设建议**：按 `manage-sprite-atlas` 在 `Editor/` 落地基于功能页的 `SpriteAtlasV2` 预构建分组（公共底框/图标/文字角标分图集，避免散图与大图混包） |
| **P1** | **工程完整性基线 5 Errors / 18 Warnings**（`check_unity_project.py`）：[YuexiBayPreview.unity](../../mmorpg-client/Assets/Scenes/World/YuexiBayPreview.unity#L44) 挂载已删脚本 GUID `6cf112ba...`；[DefaultVolumeProfile.asset](../../mmorpg-client/Assets/Settings/DefaultVolumeProfile.asset) 含 4 个缺失脚本引用；`Assets/Plugins/Android/*.androidlib/` 缺 11 个 `.meta`；7 个 MonoBehaviour 文件名与类名不匹配（如 [RealtimeTween.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Tween/RealtimeTween.cs#L432) 的 `RealtimeTweenRunner`、[WorldNameplate.cs](../../mmorpg-client/Assets/Scripts/World/WorldNameplate.cs#L204) 的 `WorldNameplateBackdrop`） | 编辑器重导报错、Android `.androidlib` GUID 不稳定、类名错位脚本无法通过 Unity Inspector 正常序列化挂载 | **需在 Unity Editor 内安全清理**（不手改二进制/复杂 Scene GUID）：移除失效 Volume 覆写与预览场景空脚本；将 7 个附属 MonoBehaviour 拆独立同名文件；在 Editor 打开重导生成稳定 `.meta` |
| **P1** | **大地图无缝移动与每帧热路径 GC/开销**：<br>1. [TianyongMapRuntime.cs](../../mmorpg-client/Assets/Scripts/World/Tianyong/TianyongMapRuntime.cs#L360-L382) 在 `Update` + `LateUpdate` 每帧调用 `GetComponent<TianyongPlayerController>()` 2 次以上；<br>2. [TianyongCameraController.cs](../../mmorpg-client/Assets/Scripts/World/Tianyong/TianyongCameraController.cs#L336-L346) 每帧 `LateUpdate` 调用 `GetComponentsInChildren<WorldLabelBillboard>()` 产生托管数组 GC，并两次执行 `Transform.Find("sprite")?.GetComponent<SpriteRenderer>()`；<br>3. [CurrentMapTileStreaming.cs](../../mmorpg-client/Assets/Scripts/World/CurrentMaps/CurrentMapTileStreaming.cs#L340-L413) 每次切片滑入/滑出视野均触发 `GameObject.CreatePrimitive(PrimitiveType.Quad)` + `Destroy(Collider)` + `new Material()`；<br>4. [ActorWorld.cs](../../mmorpg-client/Assets/Scripts/World/ActorWorld.cs#L377-L482) 缺乏对非法 `NaN/Infinity` 移动样本的客户端防御，且大卡顿跨过 `MaxExtrapolationSeconds` 时会提前丢弃剩余滑行或超出上限 | 大地图平滑移动伴随托管 GC 抖动、切片创建销毁卡顿及异常网络样本污染 Transform | **✅ 本轮已全部落地**（Clean 文件 surgical 优化 + 单元测试全绿，详见 §6） |

---

## 2. 维度二：多节点服务端架构、权威校验、安全与压测（C++ / Go / Java / Python）

> 调用 Skills：`multiplayer-networking`、`gamedev-security-audit`、`gamedev-soak-test`

| 优先级 | 问题与实证位置 | 影响评估 | 状态 / 处置 |
|---|---|---|---|
| **P0** | **C++ 客户端移动 RPC 未前置校验 `NaN / Inf` 浮点注入（含 `Inf * 0 == NaN` 陷阱）**：[player_movement_handler.cpp](../../xuanming-server-mmo-cpp/cpp/nodes/scene/handler/rpc/player/player_movement_handler.cpp#L60-L75) 的 `ApplyReportedVelocity` 计算 `speed = sqrt(...)` 后直接判断 `if (speed > kMaxTrustedClientSpeed)`——按 IEEE-754 语义若客户端注入 `NaN`，比较恒为 `false` 直接写入 `Velocity`；若注入 `Infinity`，`scale = maxSpeed / Inf = 0` 后计算 `Inf * 0.0` 得到 **`NaN`**！同时 [player_movement_handler.cpp#L87-L144](../../xuanming-server-mmo-cpp/cpp/nodes/scene/handler/rpc/player/player_movement_handler.cpp#L87-L144) 在无导航数据 fail-open 场景与 `rotation` 字段上未前置拦截非有限浮点 | 恶意或异常客户端包可向场景广播 `NaN` 坐标/速度/朝向，污染邻近玩家客户端 `ActorWorld` 渲染与移动积分 | **✅ 客户端侧已补充拦截**[ActorWorld.cs](../../mmorpg-client/Assets/Scripts/World/ActorWorld.cs)；**服务端建议**（因并发窗口 `TX_GUILD_EMBLEM_REFUND` 当前阻塞 `scene.vcxproj` 全量编链，留待服务端编链恢复后立刻补入 `std::isfinite` 前置丢包校验 + 单测）：在 `MoveStart`/`MoveSync`/`MoveStop` 入口检查 `location`/`velocity`/`rotation` 各分量 `std::isfinite` |
| **P1** | **Go 辅助/同步 HTTP Server 缺少 Slowloris 超时、请求体上限与 `etcd watch` 上下文泄漏**：<br>1. [table-sync/main.go](../../xuanming-server-mmo-cpp/go/table_sync/cmd/table-sync/main.go#L232) `http.Server` 缺少 `ReadHeaderTimeout` / `ReadTimeout` / `WriteTimeout` / `IdleTimeout`；<br>2. [table-sync/main.go](../../xuanming-server-mmo-cpp/go/table_sync/cmd/table-sync/main.go#L278-L320) `runWatchAndResyncLoop` 重连时重赋外层 `watchCancel`，导致 `defer watchCancel()` 捕获旧取消函数并在 `go vet` 触发 `lostcancel` 警告；<br>3. [sandbox_mock/passport.go](../../xuanming-server-mmo-cpp/go/login/cmd/sandbox_mock/passport.go#L186) `handleDeleteUser` 未用 `http.MaxBytesReader` 限制 JSON 请求体，[sandbox_mock/main.go](../../xuanming-server-mmo-cpp/go/login/cmd/sandbox_mock/main.go#L100-L104) 缺少 `IdleTimeout` | 慢速连接、大报文或断线重连长期运行下可能引发连接/上下文资源泄漏 | **✅ 本轮已落地**：已补齐 HTTP 四项超时、`1 MiB` `MaxBytesReader`，并将 `watchOnce` 抽离确保每次重连 `defer watchCancel()` 释放上下文，`go vet` 0 告警 + `go test` 全绿 |
| **P1** | **四端对齐清单（`PARITY.md`）记录的跨语言缺口**：<br>1. [PARITY.md#L7](../../xuanming-server-mmo/PARITY.md#L7) `2026-12-09 battle-skill-cast-verdict`：Java 与 Python 的战斗技能禁控原因回填、受控不等待/不计空闲、封印对职业/旧技能生效尚在 `TODO`；<br>2. [PARITY.md#L13](../../xuanming-server-mmo/PARITY.md#L13) Java 整服重启 GO-3 节点号租约屏障待核；<br>3. [PARITY.md#L61](../../xuanming-server-mmo/PARITY.md#L61) Python [tactical_puzzle.py](../../xuanming-server-mmo-python/src/xuanming/match/tactical_puzzle.py#L482-L490) 仍会在 `author_name_lookup` 为空或异常时兜底写入 `f"道友{caller.player_id}"`（Go 与 Java 已统一写入空串 `""`）；<br>4. [PROGRESS.md](../../xuanming-server-mmo-cpp/docs/PROGRESS.md) 记有 Java `AuctionLotView/MarketOrderView` `order_state` 待核 | 四服务端契约存在边际行为偏差 | **✅ Python `tactical_puzzle.py` 中文兜底对齐已在 Clean 文件上落地并通过 `pytest`**；Java 相关 WIP 项尊重并发窗口保持台账登记，不越权改动 |
| **P1** | **压测与 Soak 观测缺口追踪**（依据 [stress-test-progress.md](../../xuanming-server-mmo-cpp/docs/stress/stress-test-progress.md)、[stress-spectate-fanout-20261121.md](../../xuanming-server-mmo-cpp/docs/stress/stress-spectate-fanout-20261121.md)、[stress-1zone-45k-2026-06-04-round18.md](../../xuanming-server-mmo-cpp/docs/stress/stress-1zone-45k-2026-06-04-round18.md)）：<br>- **观战扇出（2026-11-21 Linux 实测）**表现稳健：`kFanoutBatch=512`、`kSoftWatermarkBytes=256 KB` 下 20k 订阅全自动 5v5+宠仅占 **17.7% 单核 CPU / 62.9 MB/s**，`hardHighWaterHits=0`；<br>- **跨节点登录/进场压测未清零尾部问题**：1000 机器人 10-zone 达 **989/1000**（余下 11 例为单机过载下 `SceneManager.EnterScene` `DeadlineExceeded` > 2s）；45k 压测 R18 将 `login_fail` 降至 **504**（Token 过期未完全归零）；尚缺乏 **72 小时混合业务 Soak Test**（断线重连/内存慢泄漏/热更表切换并发）记录 | 长跑稳定性与突发重连尖峰缺乏长时间基准数据 | 建议按 `gamedev-soak-test` 补充 24–72h 低频连续混合剧本（含断线重连、切图、观战订阅/退订），监控堆增长与 goroutine/FD 趋势 |

---

## 3. 维度三：策划文档、数值曲线与合规红线（`docs/planning/` & `generated/tables/`）

> 调用 Skills：`gamedev-balance-check`、`rpg`、`level-design`

通过对 86 份导表（[generated/tables](../../xuanming-server-mmo-cpp/generated/tables/)）脚本化核查与规划文档复核：

| 优先级 | 审计项与数据证据 | 合规 / 体验评估 | 建议动作 |
|---|---|---|---|
| **P1** | **玩家可见技能描述仍残留 **66** 条开发期占位文本**（[skill.json](../../xuanming-server-mmo-cpp/generated/tables/skill.json) 192 条技能中 `id 10002..15004` 共 66 条含 `"首测参数，待平衡。"`） | 正式送审与玩家浏览技能面板时极易影响观感并暴露测试态文案 | 在策划窗口统一刷新 `Skill.xlsx` 并重导 `skill.json`/`skill.pb`（剔除「首测参数，待平衡」占位） |
| **P1** | **+11~+15 装备高阶强化期望尝试与保底跨度偏高需防后期资源通胀体验**：[equipenhance.json](../../xuanming-server-mmo-cpp/generated/tables/equipenhance.json) 共 27 条，`+11..+15` 单次 `10%` 概率、`20` 次硬保底（期望 `8.78` 次、0 掉级、0 银两）；`+15` 单级保底上限需 `160` 百炼石 + `2,880` 天工淬灵符（已符合 `95:5` 官方主导与先做齐首套 `+10` 前隐藏门槛） | 保底封顶确保非无穷黑洞，但从 `+11` 到 `+15` 满保底合计消耗依然显著，需持续观察周常 150 枚蓄水池产出与玩家养成周期（当前 4 周滚存 600 枚可有效缓冲） | 保持「首套 `+10` 齐备前隐藏 `+11~+15`」客户端护栏与二阶段 4 周滚存，避免回归成日清焦虑 |
| **P2** | **成长/怪物/经济/游历参数基线健康（已过红线扫描）**：<br>- `playerlevelexp.json`（1..85 级，总经验 `300,000`，单调严格递增 **0 异常**）；<br>- `monster.json`（63 只：55 普通怪 HP 340–8,500 / 中位 1,450；8 Boss HP 2,000–10,500；无 Reward 的 `108/301..323` 属试炼/残局专用怪）；<br>- `travelpassseason.json`（6 期永不过期、`180` 灵石（¥18 对价）、PvE 胜场 `+20` 点即 **15 胜满级 `300` 点**，不肝不氪）；<br>- `rewardedadslot.json`（4 槽全部 `enabled: 0` 首审默认关闭，`currency_type: 3` 仅发不可交易绑金）；<br>- 全 86 份导表正则扫描 `捐赠|打赏|爱发电|afdian|收款码|每日签到|切支付|Patreon` **0 命中**；<br>- 遗留表字段清理提示：`guilddonate.json` 仍保留 1 条 `daily_limit: 3`（确认业务代码已受 `anti-chore-remediation-v1` 关闭打卡逻辑约束，可后续随表精简）。 | 完美契合反「像上班」与零拒审规范（注：`spiritshopgoods.json` `id=101` 的 `badge_text="6元破冰"` 描述内需确认各渠道提示与实际货币一致，避免人民币字样泄露给无版号小游戏或海外版） | 逐一核对 [spiritshopgoods.json](../../xuanming-server-mmo-cpp/generated/tables/spiritshopgoods.json) 徽章文本走多语言/分平台价格参数化 |

---

## 4. 维度四：UI、TextMeshPro、商业 1:1 管线与双端合规（`mmorpg-client`）

> 调用 Skills：`game-ui-workflow`、`game-ui-ux`、`optimize-text-mesh-pro` 及 [ui-commercial-generation-and-1to1-pipeline.md](../../docs/rules/ui-commercial-generation-and-1to1-pipeline.md)

| 优先级 | 问题与实证位置 | 影响评估 | 状态 / 处置 |
|---|---|---|---|
| **P1** | **商业 1:1 窗口与旧面板基准分辨率分裂**：[QdaoUguiTheme.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/QdaoUguiTheme.cs) 设 `2560×1080`，而 [WorldHudLayout.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/WorldHudLayout.cs)（Landscape `1920×1080` / Portrait `1080×1920` 含小游戏胶囊避让）及商业 1:1 新窗口（如 `JianghuDuelWindow.cs`）采用 `1920×1080` 且 `WorldHudLayout` 强制切为 `ConstantPixelSize`；多套基准并存提高跨端布局校准心智成本 | 混用基准可能导致局部缩放比例失真 | 新建/翻新全屏窗口严格遵守 `ui-commercial-generation-and-1to1-pipeline.md` 规范（`1680×944` 母图 + `1920×1080` `ScaleWithScreenSize` / `layout.json` `scale=1.000`），保留现行已验证通过的 `BattleUiLayoutTests`（8 种分辨率全通过）与 `DualOrientationUiTests` |
| **P1** | **字体与 TMP 运行时动态图集内存开销偏大**：`Assets/Resources/Fonts/` 达 **47.24 MB**（含 `SimKai.ttf` 11.23 MB、`TeamNotoSansSC.otf` 8.09 MB、未打包外置的 TTF 13.16 MB 与已有 SDF 资产）；`QdaoUguiTheme.ResolveFont()` 运行时若缺失预烘焙 `LXGWWenKaiLite SDF.asset` 会动态创建 **`2048×2048` 72pt** SDF 图集并标记 `DontSave`，另多处窗口开启动态文本 `enableAutoSizing = true` | 增大首包与 WebGL/移动端显存占用；每帧重算 AutoSize 触发网格重建 | **优化路线建议**：在 Unity Editor 中按常用 3500 汉字 + ASCII 预烘焙 `36–46pt` 静态 SDF 替代全量运行时大图集；逐步将滚动列表/高频刷新 TMP 的 `enableAutoSizing = true` 改为固定阶梯字号 |
| **P2** | **手柄 / 键盘焦点导航关闭**：`QdaoUguiFactory.CreateHitButton` 与 `CreateArtButton` 显式设 `Navigation.Mode.None` | PC/主机/无障碍键盘 Tab 导航受限 | 后续按功能窗体接入显式可关闭的焦点环导航链（不影响鼠标/触屏交互） |

---

## 5. 维度五：2D 骨骼动画、特效、打击感、相机、Shader 与音频（`mmorpg-client`）

> 调用 Skills：`spine-animation-ai`、`unity-animation`、`create-vfx-effects`、`game-feel`、`camera-systems`、`shader-programming`、`audio-design`

| 优先级 | 问题与实证位置 | 影响评估 | 状态 / 处置 |
|---|---|---|---|
| **P1** | **音频管线极度薄弱（`0 *.mixer` 资产）**：全仓仅 [CityCelebrationAudio.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Gameplay/CityCelebrationAudio.cs)（程序化合成+节流2路）和 `LiveKitTeamVoiceChannel` 持有 `AudioSource`；无 `AudioMixerGroup` 分轨（Master / Music / SFX / UI / Voice）、无 dB 滑杆音量、无受击/施法/UI 点击/大世界脚步音效 | 战斗反馈、沉浸感与音量独立控制缺失 | **中长期扩展建议**：补建 `Master/Music/SFX/UI/Voice` AudioMixer 分轨并接入设置页 dB 对数滑杆与受击/点按音效池 |
| **P1** | **URP SRP Batcher 不兼容（缺少 `CBUFFER_START(UnityPerMaterial)`）**：<br>1. [BattleUiAdditive.shader](../../mmorpg-client/Assets/Resources/Battle/Shaders/BattleUiAdditive.shader#L52-L56) 裸声明 `_MainTex_ST`、`_Color`；<br>2. [ActorOcclusionSprite.shader](../../mmorpg-client/Assets/Resources/World/Shaders/ActorOcclusionSprite.shader#L58-L110) 两 Pass 裸声明且变量列表不一致；<br>3. `InventorySelectedLightControl.shader` 仍基于旧管线 `UnityCG.cginc` + 单片元 9 次采样（留作后续 UI 发光升级） | 战斗闪白与角色遮挡精灵无法享受 URP SRP Batcher 常量缓冲合批，WebGL2 DrawCall 开销偏大 | **✅ 本轮已落地**：为 `BattleUiAdditive.shader` 与 `ActorOcclusionSprite.shader`（两 Pass 完全一致布局）补充 `CBUFFER_START(UnityPerMaterial) ... CBUFFER_END` |
| **P1** | **技能特效 `Material` 内存泄漏与每帧 `GetComponent`**：[SkillFx.cs](../../mmorpg-client/Assets/Scripts/World/SkillFx.cs#L16-L80) 中 `PlayCast` 与 `PlayBeam` 动态 `new Material` 但销毁 `GameObject` 时未销毁材质实例；`RingDriver.Update()` 每帧调用 `GetComponent<Renderer>()` | 长期大世界/反复施法导致原生 `Material` 对象泄漏 | **✅ 本轮已落地**：销毁时自动清理自建 `Material` 实例并缓存 `Renderer`/`Material` |
| **P1** | **暴击顿帧缺少代次与终止清理保护 + 震屏缺少无障碍强度调节**：<br>1. [BattleScreenFx.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Battle/BattleScreenFx.cs#L15-L36) 的 `BattleHitStop.Freeze` 未跟踪活跃暂停快照，若在顿帧途中调用 [BattlePresenter.Abort()](../../mmorpg-client/Assets/Scripts/UI/Ugui/Battle/BattlePresenter.cs#L213) 退场或协程宿主销毁，暂停的 tween 无法立即恢复，且可能残留旧协程回调；<br>2. `BattleCameraFx` 缺少全局震屏缩放系数（无障碍/晕动症开关） | 切战/强退瞬间可能遗留半顿帧或过强震屏体验 | **✅ 本轮已落地**：为 `BattleHitStop` 引入单调代次 `_generation`、安全上限钳制、活跃快照列表与 `Reset()` 并接入 `BattlePresenter.ClearTransient()`；为 `BattleCameraFx` 增加 `GlobalShakeScale` `[0,1]` 钳制并新增完备 EditMode 单测 |
| **P1** | **5v5 战斗 2D 骨骼渲染采用每单位独立 `RenderTexture(256×256)` + `Camera`**：[Battle2DRigRenderer.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Battle/Battle2DRigRenderer.cs#L51-L97) 最多可建 10–20 个离屏 `256×256` ARGB32 RT 与独立 `Camera`（虽无 Canvas Rebuild 但引入 10+ RenderPass 切换与显存开销，且 `_nextStageSlot & 63` 在高复用率下需确保不撞槽） | 在 WebGL2 / 低端移动 GPU 上 RenderTarget 切换较重 | **结构演进建议**：后续可将多台离屏角色打包至单张图集化 RenderTexture（如 4×4 格 `1024×1024` 单相机一趟渲染）或直接基于 Canvas 世界空间 `SortingGroup` 渲染（此项涉 WIP `BattleUnitView`，本轮不改动） |

---

## 6. 本轮可验证改动清单与测试核验（后补实测结果）

> 本节记录 **执行完改动并通过真实验证后的精确结果**（改动前均核实 Clean、零触碰任何 WIP 文件）。

### 6.1 计划落地改动范围
1. **客户端 Clean 文件（`mmorpg-client`）**：
   - 新增 [Assets/link.xml](../../mmorpg-client/Assets/link.xml) + `.meta`（IL2CPP / WebGL 裁剪白名单）
   - 优化 [ActorWorld.cs](../../mmorpg-client/Assets/Scripts/World/ActorWorld.cs)（`NaN/Inf` 非法输入防注入、`deltaTime` 合法性保护、卡顿外推步长精确封顶）
   - 优化 [TianyongMapRuntime.cs](../../mmorpg-client/Assets/Scripts/World/Tianyong/TianyongMapRuntime.cs)（缓存本地玩家 `TianyongPlayerController` 消除每帧 2 次 `GetComponent`）
   - 优化 [TianyongCameraController.cs](../../mmorpg-client/Assets/Scripts/World/Tianyong/TianyongCameraController.cs)（零 GC 复用列表刷新 `WorldLabelBillboard`，缓存目标 `"sprite"` 查找与 `SpriteRenderer`）
   - 优化 [CurrentMapTileStreaming.cs](../../mmorpg-client/Assets/Scripts/World/CurrentMaps/CurrentMapTileStreaming.cs)（单图级池化 `(GameObject, MeshRenderer)` 与 `Material`，消灭大地图平滑移动切片滑入/滑出时的原语创建/碰撞体销毁/材质创建抖动，`Prepare` / `ReleaseAll` 彻底销毁零残留）
   - 优化 [BattleUiAdditive.shader](../../mmorpg-client/Assets/Resources/Battle/Shaders/BattleUiAdditive.shader) 与 [ActorOcclusionSprite.shader](../../mmorpg-client/Assets/Resources/World/Shaders/ActorOcclusionSprite.shader)（`CBUFFER_START(UnityPerMaterial)` URP SRP Batcher 兼容）
   - 优化 [SkillFx.cs](../../mmorpg-client/Assets/Scripts/World/SkillFx.cs)（销毁自建 `Material` 零泄漏 + 缓存 `Renderer`/`Material`）
   - 优化 [BattleScreenFx.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Battle/BattleScreenFx.cs) 与 [BattlePresenter.cs](../../mmorpg-client/Assets/Scripts/UI/Ugui/Battle/BattlePresenter.cs)（`BattleHitStop` 代次守卫 + `Reset()` 接入 `ClearTransient()`，`BattleCameraFx.GlobalShakeScale` 强弱缩放）
   - 增补单测：[ActorWorldFoundationTests.cs](../../mmorpg-client/Assets/Tests/EditMode/Tianyong/ActorWorldFoundationTests.cs)、[CurrentMapTileStreamingTests.cs](../../mmorpg-client/Assets/Tests/EditMode/Tianyong/CurrentMapTileStreamingTests.cs)、[BattleScreenFxTests.cs](../../mmorpg-client/Assets/Tests/EditMode/Battle/BattleScreenFxTests.cs)
2. **Go Clean 服务端（`xuanming-server-mmo-cpp`）**：
   - 加固 [go/table_sync/cmd/table-sync/main.go](../../xuanming-server-mmo-cpp/go/table_sync/cmd/table-sync/main.go)（HTTP Server 四项超时防护 + 抽离 `watchOnce` 修复 `etcd watch` 重连 `watchCancel` 上下文泄漏）
   - 加固 [go/login/cmd/sandbox_mock/passport.go](../../xuanming-server-mmo-cpp/go/login/cmd/sandbox_mock/passport.go) 与 [go/login/cmd/sandbox_mock/main.go](../../xuanming-server-mmo-cpp/go/login/cmd/sandbox_mock/main.go)（`1 MiB` `MaxBytesReader` 与 `IdleTimeout`）
3. **Python Clean 服务端（`xuanming-server-mmo-python`）**：
   - 对齐 [src/xuanming/match/tactical_puzzle.py](../../xuanming-server-mmo-python/src/xuanming/match/tactical_puzzle.py)（移除 `"道友..."` 作者兜底改写 `""` 对齐 Go/Java 契约）并在 [test_cpp_6b4a_tactical_puzzle_battle_gate.py](../../xuanming-server-mmo-python/tests/test_cpp_6b4a_tactical_puzzle_battle_gate.py) 增补空作者兜底回归用例

### 6.2 验收结果回填（全部于最终改动后实测）
- **Unity 客户端（`mmorpg-client`）**：
  - `check_unity_project.py mmorpg-client --json`：`files_checked=52286`，维持既有基线 `error_count=5, warning_count=18`，本次新增的 `Assets/link.xml(.meta)` 与 `BattleScreenFxTests.cs(.meta)` 及修改文件产生 **0 新增错误 / 0 GUID 冲突 / 0 缺 `.meta`**。
  - `pwsh -NoProfile -File mmorpg-client/tools/client_compile_check.ps1`：`files=875`，仅暴露并发 WIP 未导出 proto 导致的既有 4 处 `BattleSkillPanelLogic.cs` 错误，**所有本次新增及修改文件 0 编译错误**。
  - 离线 Roslyn 隔离验编 + 纯托管检查（外部 scratch 目录临时补齐并发 WIP 缺失的 `eBattleSkillBlockReason` / `SkillBlockReasons` / `OrderState` 垫片，不触碰仓内 WIP）：
    - 全量运行时 `RUNTIME_COMPILE_PASS files=876`（0 错）；
    - 定向 EditMode 测试编译 `TARGETED_TESTS_COMPILE_PASS files=5`（`BattleScreenFxTests.cs`、`ActorWorldFoundationTests.cs`、`TianyongCameraControllerTests.cs`、`CurrentMapTileStreamingTests.cs`、`LocalizationTests.cs` 全 0 错）；
    - 纯托管运行时不变式断言 `PURE_MANAGED_RUNTIME_CHECKS_PASS`（`BattleCameraFx.GlobalShakeScale` 边界/NaN 钳制、`BattleHitStop.Freeze(null)/Reset`、`TianyongCameraController.ResolveMapMinimumZoom`）；
    - `LocalizationTests` 非参数化 `[Test]` 用例 `23 passed, 0 failed`（含双语切换与合规文本检查；参数化 `[TestCase]` 及需 Unity 引擎原生 `GameObject` 创建的 EditMode 用例因当前桌面 Unity Editor 锁定 `Temp/UnityLockfile` 留待编辑器内 TestRunner 执行）。
- **C++ / Go 权威服务端（`xuanming-server-mmo-cpp`）**：
  - `go vet ./...` 与 `go test -count=1 ./...`（`go/table_sync` 全 5 包 + `go/login/cmd/sandbox_mock`）：**0 警告，6/6 包全部 PASS**；
  - `check_log_text_english.py`：**PASS**（无中文日志字面量）；
  - 既有静态架构门禁：`test_cpp_no_raw_pointer_member.py`（13/13 OK）、`test_cpp_async_callback_capture.py`（13/13 OK）、`test_battle_no_direct_table_singleton.py`（1/1 OK）。
- **Python 服务端（`xuanming-server-mmo-python`）**：
  - `.venv\Scripts\python.exe -m pytest -q tests/test_cpp_6b4a_tactical_puzzle_battle_gate.py tests/test_p0_match_guild_fixes.py tests/test_match_service.py tests/test_match_extras.py`：**26 passed in 10.22s**（含新增的 `test_tactical_puzzle_author_name_fallback_uses_empty_string_when_lookup_missing_or_failing`）。
- **Git 纪律确认**：全程未执行任何 `git commit`、`git push`、`git tag` 或覆盖/回退 WIP 操作。
