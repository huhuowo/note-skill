---
name: web-motion-aesthetics
description: >-
  Use this skill when designing, building, or upgrading interactive HTML/CSS/JS
  web pages, dashboards, lounges, documentation portals, or learning apps.
  Provides web visual aesthetics rules, 60fps rendering pipeline guardrails,
  anti-defensive-mediocrity design principles, curated high-star GitHub motion
  assets, and zero-build vanilla HTML/CSS/SVG/Canvas/Shader recipes.
---

> 公开发布脱敏版 · 版本日期：`2026-12-03`（每周日定期同步更新；已去除本地私有路径与内部协作信息）

# 网页前端视觉、动效架构与美学守则（必读总纲）

> **定位与分工**：本 Skill 是全员编写**交互式 HTML 网页前端**（圆桌厅堂、小课堂教程页、本机工作台、展示落地页）时的**必读总纲**；与专注“代码出视频（Remotion / HyperFrames / Manim / SRT 音画同步）”的 `ai-code-animation` 互为姊妹篇，边界清晰、不混用。
> **遵循原则**：严格落实 `<workspace-path>`「网页前端视觉与动效美学守则（2026-12-02）」与「防空转红线」。

---

## 一、先定场景：两档网页的视觉与动效尺度

动手写第一行 CSS 之前，先给页面定性——**绝不拿展示页的炫技去毁掉工作台的阅读体验**：

| 页面档位 | 典型场景 | 视觉底色策略 | 动效职责 | 绝对禁区 |
| :--- | :--- | :--- | :--- | :--- |
| **A 档：高频工作台 / 长阅读** | AI 圆桌厅堂、小课堂教程、排障工具台 | **克制静态质感**（低饱和纸纹噪点、极柔和弥散光斑、清晰明暗层级与轻毛玻璃） | **动效即信息**：只用微交互传递状态（AI 思考流光边框、新消息 FLIP 平滑滑入、可折叠区块平滑展开） | 禁常驻全屏高帧率流体/3D 背景抢读字视线；禁无意义的持续跳动元素 |
| **B 档：沉浸展示页 / 入口厅** | 个人主页、作品展厅、产品落地页、专题封面 | **高辨识度氛围层**（极光/星云 Shader、粒子连线、非对称 Bento 构图、大字号排版反差） | **动效即叙事**：入场交错编排、鼠标聚光灯/微倾反馈、滚动叙事与空间景深 | 禁为堆特效导致首屏卡顿或风扇起飞；必须提供降级与休眠机制 |

---

## 二、反防御性平庸（破除「AI 蓝紫罐头味」）

AI 写前端时最容易滑进安全区平庸：**纯白或深灰底 + 廉价紫蓝渐变按钮 + 等宽均匀排布的圆角卡片 + 全员 `transition: all 0.3s ease`**。

**强制反制清单**：
1. **建立唯一视觉重心**：明确“主信息区 / 辅助区 / 强调信号”三级权重，禁止所有卡片同等亮度、同等边框、同等阴影。
2. **用材质代替廉价渐变**：用极微弱的 SVG 噪点纹理（`feTurbulence`）、多层低透明度弥散光斑、细腻的 `1px` 半透明高光描边（`rgba(255,255,255,0.08)` 或纸面暖灰描边）建立质感。
3. **拒绝呆板速度曲线**：
   - 入场/展开用**快出慢停**的强减速曲线：`cubic-bezier(0.16, 1, 0.3, 1)`（Expo Out 手感）；
   - 退场用**干脆收尾**：`cubic-bezier(0.4, 0, 1, 1)`，时长短于入场（通常 `150ms–200ms`）；
   - 可打断交互（拖拽、磁吸、高频开关）优先用**弹簧物理模型**或 **FLIP**，绝不写死僵硬的 `linear`。
4. **软审美保留高方差**：做新风格选型时，主动给人类提供 **2 套风格锋芒分化的候选方向**（如「深夜暖墨书房」vs「清透冷纸实验室」），不在内部自我妥协成四平八稳的中间色。

---

## 三、渲染管线与 60fps 性能铁律（硬底线）

浏览器单帧预算为 **16.6ms（60Hz）** 或 **8.3ms（120Hz）**（其中每帧 JS 建议控制在 **10ms 以内**），每帧像素管线（Pixel Pipeline）顺序为：
`JS → Style → Layout（重排） → Paint（重绘/栅格化） → Composite（GPU 合成）`

1. **合成层优先铁律**：高频动画优先驱动 `transform` 与 `opacity`（用 CSS `animation`/`transition` 或 Web Animations API 声明才能整段跑在合成线程；`rAF` 每帧改仍依赖主线程）；**严禁在动画帧里高频读写 `width` / `height` / `top` / `left` / `margin`** 触发全页 Layout 重排。注意 `backdrop-filter`（背后变化时实时重模糊）以及渐变/聚光灯动效均走 Paint 或较高 GPU 开销，**不可大面积/多层叠用或铺满全屏**。
2. **按元素量级选渲染引擎**：
   - `< 50` 个 UI 元素交互 → **纯 CSS Composite / FLIP**；
   - `50–1,000+` 粒子/星网/波形 → **`<canvas>` 2D**（绕开 DOM 树开销）；
   - 全屏流体/极光/丝绸/3D 空间 → **WebGL / WebGPU Shader**（GPU 并行算像素）。
3. **重型动效三件套防线（缺一不可）**：
   - **一键开关**：给用户提供“静态省电 / 动态氛围”切换；
   - **后台休眠**：监听 `document.visibilitychange`，切后台（`document.hidden === true`）立即暂停 `requestAnimationFrame`；
   - **无障碍尊重**：CSS 写 `@media (prefers-reduced-motion: reduce)`，JS 读取 `matchMedia` 自动降级为无位移静帧。

---

## 四、工程架构铁律：「扒原理」优于「搬框架」

- **原生零构建项目**（如本机圆桌 v3、离线互动 HTML 教材）：
  - **严禁**为了用某个好看的流光边框或粒子背景，把零依赖 HTML 改造成重型 React + Vite + Tailwind 构建链；
  - 面对 `React Bits` / `Magic UI` 等高 Star 组件库，正确姿势是**拆解其底层原理（CSS `@property`、SVG `stroke-dashoffset`、GLSL 片元着色器），剥离成 30–80 行原生无依赖代码直接移植**。
- **已有 React / Next.js / Tailwind 工程**：再按需接入 `Motion`、`Magic UI`、`React Bits` 等生态组件。

---

## 五、按需选读分册索引（精而狠书架）

> 用到具体素材选型或代码落地时，再按需读取下方 `references/` 分册，避免一次塞满上下文：

| 选读分册 | 内容概要 | 何时读取 |
| :--- | :--- | :--- |
| [references/github-high-star-catalog.md](references/github-high-star-catalog.md) | 5 大流派 × 15 个 GitHub 高 Star 标杆仓库矩阵（含近似 ★ 数、底层管线、零构建适配度与扒皮策略） | 需要找灵感、查某类动效的权威开源标杆、或评估引入哪种动效库时 |
| [references/vanilla-recipes.md](references/vanilla-recipes.md) | 6 套零构建可直接抄用的原生配方（纸纹噪点底色、CSS `@property` 流光边框、SVG 光束连线、鼠标聚光灯卡片、原生 FLIP 平滑重排、带休眠守卫的 `rAF` 模板） | 直接改造圆桌厅堂、小课堂 HTML 或手搓原生页面动效时 |

---

## 六、实战沉淀区（飞轮回流，防空转）

> 每次真实改造页面踩出的参数、配色或坑点，按「**症状 → 改法 → 边界**」追加于此（注明日期与实测状态）。严守防空转红线：**只沉淀经真实页面验证过的有效配方，不囤纸上谈兵的空规则**。

- *2026-12-02（首建基线）*：已完成五大流派高 Star 调研与美学总纲落盘，待首轮圆桌厅堂或实战页面改版后回流首批实测配色与参数。
