# 2D / 2.5D 大图移动发虚与位移非线性排查及通用修复指南（跨项目参考）

> **适用范围**：所有采用 **高清拼接/流式分片大地图 + 正交俯视/等距跟镜** 的 2D / 2.5D 游戏（Unity URP、Godot、Cocos、Unreal、WebGL2 小游戏与原生 App 均适用）。  
> **参考落地项目**：`mmorpg-client`（归元城 `40960×20480` 等 50+ 张超高清分片地图，2026-12-10 改造）。

---

## 一、典型症状与根因对照表

当玩家在 2D/2.5D 地图中走动，出现 **「移动时地图发虚/糊边/闪烁」** 与 **「地图位移不是线性、发飘、停步还在滑」** 时，通常由以下三个根因叠加导致：

| 症状 | 根因 | 量化判断标准 |
|---|---|---|
| **起步慢→加速→拐弯拉弧→停步后地图继续滑行** | 相机跟随使用了带速度状态的弹簧/指数阻尼（如 `Vector3.SmoothDamp`、`Lerp`） | 稳态拖尾像素：$\text{lag\_px} = \dfrac{v \cdot \tau \cdot H_{\text{screen}}}{2 \cdot S_{\text{ortho}}}$。例：`v=18 u/s`、`τ=0.18s`、`S=24`、`1080p` 下拖尾 **73 px**，近景 `S=8` 下达 **219 px** |
| **静止很清晰，一移动屋瓦/地砖/细线就发虚、闪烁、重影** | 超高清分片地图为防拼缝关闭了 Mipmap（`mipmapCount == 1`），高缩小倍率下仅做 1 次 `Bilinear` 采样，触发高频空间/时间欠采样混叠 | 单屏幕像素覆盖源纹素数：$F = \dfrac{2 \cdot S_{\text{ortho}} \cdot \text{PPU}}{H_{\text{screen}}}$。只要 $F > 1.25$ 就会开始出现运动闪烁；归元城 `PPU=128`、`S=24`、`1080p` 下 $F = \mathbf{5.69\times}$（720p 下达 $8.53\times$） |
| **持续朝一个方向跑时，屏幕前沿短暂露模糊底图或轻微掉帧** | ① 宽屏视口下流式预取仅查当前 `view` 且排序锚点偏向屏幕中心，优先预取两侧而非正前方；② 每帧空间查询 `new` 数组触发周期性 GC | 移动速度跨块周期 $\le 1\text{s}$ 且单块为 `2048×2048` 时，未提前 1 块预取就会在前沿露出低清总览图 |

---

## 二、为什么不采用两个常见“踩坑方案”？

1. **不要靠“相机坐标取整到屏幕像素（Pixel Snap）”来治发虚**：
   - Pixel Snap 只适合低分辨率像素风（`Point` 采样）；对高清手绘大图而言，斜向移动或非整数 `px/frame` 步进时，强行取整会制造 `6, 7, 7, 6` 的 1 像素锯齿步进，反而让位移变成阶梯抖动。
2. **不要贸然给独立地图分片开启 Unity 自动 Mipmap**：
   - 独立切分且无 mip 边缘扩边（gutter）的分片，自动降采样会在拼缝及透明/填充裁剪边产生黑线渗色；
   - 还会额外增加 **+33% 显存**、拉长异步加载解码时间，且非 2 次幂缩放（如 `5.69×` 介于 mip2=4× 与 mip3=8× 之间）用 Trilinear 混合反而比精确像素足迹盒滤更糊。

---

## 三、三步标准改造方案（可直接复用到其他游戏）

### 改造 1：相机改为 1:1 线性跟随（根治“位移不是线性”）

**核心原则**：角色位移走线性匀速（`pos += velocity * dt`）时，相机在 `LateUpdate` 中 **1:1 直接锁定目标焦点**，仅保留地图边界钳制与近景构图偏移；**滚轮缩放仍可保留指数缓动**（不影响平移动作线性度）。

**改前（非线性弹簧滞后）**：
```csharp
if (_target != null)
    _focus = Vector3.SmoothDamp(
        _focus,
        ClampFocus(TargetFocus(_camera.orthographicSize), _camera.orthographicSize),
        ref _velocity,
        0.18f,
        Mathf.Infinity,
        Mathf.Max(0.0001f, deltaTime));
```

**改后（严格 1:1 线性同步）**：
```csharp
// 1:1 线性锁定目标焦点，消除 SmoothDamp 弹簧起停滞后与非线性地图位移。
if (_target != null)
    _focus = TargetFocus(_camera.orthographicSize);

_focus = ClampFocus(_focus, _camera.orthographicSize);
_focus = KeepCloseUpFrameVisible(_focus, _camera.orthographicSize);
PositionCamera();
```

**同时清理**：删除不再使用的 `_velocity` 状态字段，避免在切换地图或边界钳制时残留速度脉冲。  
**帧序要求**：角色移动在 `Update()` 完成，相机 `Tick()` 必须在 `LateUpdate()` 执行，且流式分片更新与名牌刷新紧随相机最终位置之后，杜绝 1 帧错位。

---

### 改造 2：基于屏幕像素足迹（`ddx/ddy`）的自适应双线性盒滤着色器（根治“移动发虚”）

**核心思想**：利用单次硬件双线性采样天然覆盖 `2×2` 纹素的特性，在片元着色器中用 `ddx(uv)` / `ddy(uv)` 精确算出当前 1 个屏幕像素覆盖多少源纹素，按需分档做精确盒滤——**零额外显存、零分片拼缝、不改任何贴图资源或 `.meta`**。

#### 分档策略与 Nyquist 覆盖对照

| 档位 | 条件（`maxFootprint` 纹素/像素） | 采样方式 | 完整无漏覆盖范围 | 典型场景 |
|---|---|---|---|---|
| Tier 0 | `<= 1.25` | 1 tap（原生双线性） | `<= 2×` | 近景特写 / 低密度原图，零软化、零额外开销 |
| Tier 1 | `1.25 ~ 3.6` | 2×2 = 4 taps（`±0.25 * d`） | `<= 4×` | 中高清 2×~3.5× 地图 |
| Tier 2 | `3.6 ~ 6.2` | 3×3 = 9 taps（`{-1/3, 0, +1/3} * d`） | `<= 6×` | 超高清 4K/40K 地图默认视野（如 `5.69×`） |
| Tier 3 | `> 6.2` | 4×4 = 16 taps（`{-3/8, -1/8, +1/8, +3/8} * d`） | `<= 8×` | 720p 小窗或大幅拉远视野 |

#### 必须守住的 5 个工程细节（照抄防坑）

1. **分支内一律用 `SAMPLE_TEXTURE2D_LOD(..., 0)`**：`ddx`/`ddy` 在 `if` 之前算出；分支里用显式 mip 0 采样，彻底避免 D3D11/Metal/WebGL2 的“流控内隐式梯度”编译报错（`X4000`/`X4121`）。
2. **严格钳制所有采样点到当前分片有效 UV 区间**：
   ```hlsl
   float2 stMin = min(_MainTex_ST.zw, _MainTex_ST.zw + _MainTex_ST.xy);
   float2 stMax = max(_MainTex_ST.zw, _MainTex_ST.zw + _MainTex_ST.xy);
   float2 halfTexel = 0.5 * _MainTex_TexelSize.xy;
   float2 uvMin = max(stMin, halfTexel);
   float2 uvMax = min(stMax, 1.0 - halfTexel);
   uvMin = min(uvMin, uvMax);
   ```
   这样无论分片内部拼缝，还是经过 `_MainTex_ST` 裁切掉黑填充区的边缘分片，**绝不会采出越界黑边或渗色**。
3. **透明地图采用预乘权重累加后还原**：透明边缘像素常见 `(0, 0, 0, 0)`，直接算术平均会把黑色混入边缘产生黑边；改为累加 `rgbSum += s.rgb * s.a; alphaSum += s.a;` 后按 `alphaSum > 1e-4h ? rgbSum / alphaSum : 0` 还原即可。
4. **SRP Batcher 与双端兼容**：
   - 将 `_MainTex_ST`、`_MainTex_TexelSize`、`_Color` 全部放进 `CBUFFER_START(UnityPerMaterial)`；
   - 使用 `#pragma target 3.0`、零 `#pragma multi_compile` 单变体，原生兼容桌面、iOS/Android IL2CPP 与微信/抖音小游戏 WebGL2（OpenGL ES 3.0）。
5. **材质工厂双通道接管 + 安全回退**：
   - 不透明地图优先加载自定义 `World/CurrentMapUnlitOpaque`，失败时回退 `Universal Render Pipeline/Unlit`；
   - 透明地图优先加载 `World/CurrentMapUnlitTransparent`（含透明预乘版采样），同样保留回退链。

#### 核心 HLSL 模板（不透明版，可直接移植到任意引擎 GLSL/WGSL/HLSL）

```hlsl
half4 SampleCurrentMapOpaque(float2 uv)
{
    float2 duvdx = ddx(uv);
    float2 duvdy = ddy(uv);
    float2 footprint = float2(
        length(float2(duvdx.x, duvdy.x)),
        length(float2(duvdx.y, duvdy.y)));
    float2 texelFootprint = footprint * _MainTex_TexelSize.zw;
    float maxFootprint = max(texelFootprint.x, texelFootprint.y);

    if (maxFootprint <= 1.25)
        return SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, uv, 0);

    float2 stMin = min(_MainTex_ST.zw, _MainTex_ST.zw + _MainTex_ST.xy);
    float2 stMax = max(_MainTex_ST.zw, _MainTex_ST.zw + _MainTex_ST.xy);
    float2 halfTexel = 0.5 * _MainTex_TexelSize.xy;
    float2 uvMin = min(max(stMin, halfTexel), min(stMax, 1.0 - halfTexel));
    float2 uvMax = min(stMax, 1.0 - halfTexel);

    if (maxFootprint <= 3.6)
    {
        float2 dx = duvdx * 0.25, dy = duvdy * 0.25;
        half4 c = SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, clamp(uv - dx - dy, uvMin, uvMax), 0);
        c += SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, clamp(uv + dx - dy, uvMin, uvMax), 0);
        c += SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, clamp(uv - dx + dy, uvMin, uvMax), 0);
        c += SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, clamp(uv + dx + dy, uvMin, uvMax), 0);
        return c * 0.25h;
    }

    if (maxFootprint <= 6.2)
    {
        float2 sx = duvdx * (1.0 / 3.0), sy = duvdy * (1.0 / 3.0);
        half4 c = 0.0h;
        [unroll] for (int y = -1; y <= 1; y++)
        [unroll] for (int x = -1; x <= 1; x++)
            c += SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, clamp(uv + sx * (float)x + sy * (float)y, uvMin, uvMax), 0);
        return c * (1.0h / 9.0h);
    }

    float2 sx4 = duvdx * 0.25, sy4 = duvdy * 0.25;
    half4 sum = 0.0h;
    [unroll] for (int j = 0; j < 4; j++)
    [unroll] for (int i = 0; i < 4; i++)
        sum += SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, clamp(uv + sx4 * ((float)i - 1.5) + sy4 * ((float)j - 1.5), uvMin, uvMax), 0);
    return sum * 0.0625h;
}
```

> **低端移动 / WebGL2 调优提示**：如在低端核显或低端手机上拉远视野时 `4×4`（16 taps）出现填充率压力，可移除 Tier 3，将最高档收口在 `3×3`（9 taps），既可保持极低开销又覆盖绝大多数常见视野。

---

### 改造 3：宽屏前沿分片预取 + 零每帧查询 GC（减少平移露底图与微卡顿）

1. **预取锚点对准视口前沿而非中心**：
   ```csharp
   var prefetchCenter = view.center + new Vector2(
       _prefetchDirection.x * (view.width * 0.5f + tileWidth * 0.5f),
       _prefetchDirection.y * (view.height * 0.5f + tileHeight * 0.5f));
   ```
   避免宽屏时（例如 `85×48`）上下两侧分片离中心更近而抢占前进方向分片的预取预算。
2. **沿前进方向扩展 1 块宽度的候选查询框**：
   ```csharp
   var queryView = view;
   if (_prefetchDirection.sqrMagnitude > 0.0001f)
   {
       float leadX = _prefetchDirection.x * tileWidth;
       float leadY = _prefetchDirection.y * tileHeight;
       queryView = Rect.MinMaxRect(
           view.xMin + Mathf.Min(0f, leadX),
           view.yMin + Mathf.Min(0f, leadY),
           view.xMax + Mathf.Max(0f, leadX),
           view.yMax + Mathf.Max(0f, leadY));
   }
   ```
   仍保持「可见块权重 `<` 预取块权重」硬隔离，绝不因预取挤掉可见块。
3. **复用空间索引查询缓冲数组**：将每帧 `new Point[4]` 改为类成员 `private readonly Point[] _queryPolygon = new Point[4];`，消除 `LateUpdate` 持续移动期间的每帧堆分配。

---

## 四、`mmorpg-client` 参照实现文件清单

其他项目接入时可直接对照以下 8 个文件：

| 文件（相对 `mmorpg-client/`） | 改动说明 |
|---|---|
| `Assets/Scripts/World/Tianyong/TianyongCameraController.cs` | 去除 `SmoothDamp` 与 `_velocity`，改为每帧 1:1 线性锁定目标焦点 |
| `Assets/Resources/World/Shaders/CurrentMapUnlitOpaque.shader`（及 `.meta`） | 新增不透明地图自适应抗锯齿 URP 单变体着色器 |
| `Assets/Resources/World/Shaders/CurrentMapUnlitTransparent.shader` | 升级透明地图着色器，加入预乘权重自适应抗锯齿采样 |
| `Assets/Scripts/World/CurrentMaps/CurrentMapSurfaceMaterial.cs` | 不透明材质优先选用 `World/CurrentMapUnlitOpaque` 并保留回退链 |
| `Assets/Scripts/World/CurrentMaps/CurrentMapTileStreaming.cs` | 预取锚点对准视口前沿 + 沿移动方向扩展 1 块查询范围 |
| `Assets/Scripts/World/CurrentMaps/CurrentMapHexGrid.cs` | 复用 `_queryPolygon` 消除每帧空间查询数组 GC |
| `Assets/Tests/EditMode/Tianyong/TianyongCameraControllerTests.cs` | 线性跟镜单测：逐帧校验 `cameraDelta == playerDelta`、反向即刻同步、停步零滑行 |
| `Assets/Tests/EditMode/Tianyong/CurrentMapTileStreamingTests.cs` | 宽屏前沿预取单测：验证移动前前沿列即被纳入预取 |

---

## 五、新游戏迁移与验收清单

1. **相机线性度单测**：在固定步长下连续运行 120 帧匀速位移、突然反向 1 帧、停步 30 帧，断言：
   - 匀速期间每帧 `|cameraDelta - playerDelta| <= 1e-4`；
   - 停步后次帧起位移严格为 `0`（零惯性拖尾）；
   - 边界与缩放期间视野四边永不露出地图外缘。
2. **着色器与画质验收**：
   - 检查运行期 Console 无 Shader 编译警告或回退；
   - 分别在近景（$F \le 1.25$）、默认视野（$F \approx 4\sim 6$）、拉远/小窗（$F > 6$）下连续直线/斜向移动，确认细线屋瓦无闪烁发虚、分片接缝与透明裁剪边无黑线；
   - 核对材质与分片无新增显存占用。
3. **流式预取验收**：在宽屏默认缩放下持续向东/西/南/北移动，确认即将入画的下一列/行分片在进入视野前已进入 `Wanted` 队列并开始异步加载，不暴露模糊底图。

---

## 六、地图独立透明摆件（`shared_props`）“单图极清、进游戏观感劣化”排查与统一规范（2026-12-25 追加）

当 2D/2.5D 地图采用「中立底图 + 上层透明节庆/装饰摆件（`shared_props`）」方案时，即使单张透明 PNG 原画极清、与角色同画风，接入引擎后仍常见 **“进游戏瞬间发糊、边缘脏毛刺、画面杂乱、像浮在地面上的贴纸”** 的强烈落差。经 `mmorpg-client` 实机逐层排查，根因集中在以下 **3 项渲染与配置断层**，后续所有项目强制统一规避：

| 问题维度 | 实测根因（`mmorpg-client` 对应路径） | 实机劣化表现 | 强制修复标准 |
|---|---|---|---|
| **1. 贴图导入与 Shader 未对齐主角管线** | ① `YunyinComparisonPreviewImporter.cs` 对 `shared_props/*.png` 开启了 `mipmapEnabled = true`、`mipMapsPreserveCoverage = 0`、`Trilinear`；<br>② `MapPropOcclusionSprite.shader` 仅做普通单次 `SAMPLE_TEXTURE2D`，且用 `Queue="AlphaTest"` + `clip(tex.a - 0.5)` 双 Pass 硬切；<br>③ 对比主角 `ActorOcclusionSprite.shader` 则关闭 Mipmap、采用 **4 档 `ddx/ddy` 预乘二项式帐篷超采样** + 轻量前景提鲜（饱和 `1.07` / 对比 `1.06` / 亮度 `1.02`）。 | 默认视距下摆件缩至 `100–150px`，掉进糊掉的低级 Mip（墨线、眼睛与汉字发肉发糊）；半透明丝带、毛绒边与光晕被 `AlphaTest` 硬切出灰暗锯齿。 | 透明摆件贴图强制 **`mipmapEnabled = false` + `Bilinear`**；`MapPropOcclusionSprite.shader` 同步接入与主角同款的 **4 档 `ddx/ddy` 预乘帐篷超采样**与柔滑抗锯齿边缘，消除角色与摆件的清晰度断层。 |
| **2. 节庆分组字段错配导致双节混摆** | 全 9 张地图 `scene.json` 的 `placements[].layer` 均写了 `"common"`，真正节庆标记在 `props[].festivalLayer`（`"spring"` / `"mid-autumn"`）；但 `CurrentMapPlan2Scene.cs` 与 `YunyinComparisonPreview.cs` 的 `PropSpecDoc` 漏读 `festivalLayer`，仅按 `pl.layer` 分组。 | `_springObjects` 与 `_midAutumnObjects` 恒为空，大红春节与粉金中秋全部同时混摆在同一张地图里，冷暖色系冲突且切季开关失效。 | `PropSpecDoc` 补齐 `festivalLayer` 字段；分组按 `pl.layer` 优先，遇 `"common"`/空值时回退 `spec.festivalLayer`；离线预览台与正式运行时均需严格支持单季独立显隐切换。 |
| **3. 跨图比例失控 + 冷青黑硬椭圆投影** | ① 摆件 `placements[].scale` 未按 `MapVisualScalePolicy` 的真实人物身高统一标定（例：`main` 主角 `8.04m` 而小生肖达 `10–14m`；`map40140` 主角仅 `1.69m` 而摆件竟放大至 `25–53m`）；<br>② 接触阴影硬编码冷青黑色 `Color(0.08f, 0.16f, 0.18f, 0.25~0.34f)`。 | 摆件大过主角甚至压过建筑，暖红/奶油金物件脚下顶着一块冷青黑椭圆，强烈产生“贴纸悬浮感”。 | 全图摆件世界尺寸统一锚定该图真实人物身高（小摆件约 `0.45–0.75×` 人高，大型彩门/神台约 `1.2–1.8×` 人高）；脚底接触影改为低饱和暖棕柔和接地微影。 |

