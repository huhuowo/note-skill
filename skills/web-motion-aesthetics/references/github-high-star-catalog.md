> 公开发布脱敏版 · 版本日期：`2026-12-03`（每周日定期同步更新；已去除本地私有路径与内部协作信息）

# GitHub 高 Star 网页视觉与动效标杆资产库（按 5 大流派分类）

> **核验日期**：2026-12-02（Star 数为公开检索快照近似值，已标 `~`，选型前可按需复查最新仓库状态）。
> **使用姿势**：原生零构建 HTML 项目优先选「零构建友好度 = 高」的仓库，或对标杆组件执行「扒原理移植」（见 `vanilla-recipes.md`）。

---

## 流派一：纯 CSS 声明式动效与微交互（零运行时）

**底层管线**：CSS `@keyframes` / `transition` / `@property` / 伪元素 / SVG 滤镜，优先停留在 GPU Composite 合成层。

| 仓库 | 近似 ★ | 核心卖点 | 零构建友好度 | 推荐用法 |
| :--- | :--- | :--- | :--- | :--- |
| [animate-css/animate.css](https://github.com/animate-css/animate.css) | ~83.1k | 经典跨浏览器 CSS 关键帧动效合集 | **极高**（单 CSS 文件） | 按需摘取 2–3 个克制入场关键帧，勿整包乱用夸张弹跳 |
| [uiverse-io/galaxy](https://github.com/uiverse-io/galaxy) | ~15.5k | 社区高星开源纯 CSS/Tailwind UI 元件大仓库（按钮、玻璃卡片、加载器、开关） | **极高**（直接抄 CSS） | 找按钮质感、加载指示器、卡片微交互的最高效灵感库 |
| [chokcoco/CSS-Inspiration](https://github.com/chokcoco/CSS-Inspiration) | ~10.8k | 中文前端圈顶级 CSS 奇技淫巧与视觉灵感库（另含 `iCSS` ~20.6k ★） | **极高**（纯 CSS 原理） | 查混合模式、滤镜、流光、毛玻璃、边框动画的底层 CSS 原理 |

---

## 流派二：JS 时间轴、弹簧物理与布局编排引擎

**底层管线**：`requestAnimationFrame` + 缓动方程 / 阻尼弹簧物理（$F = -kx - cv$）/ FLIP 几何反演。

| 仓库 | 近似 ★ | 核心卖点 | 零构建友好度 | 推荐用法 |
| :--- | :--- | :--- | :--- | :--- |
| [juliangarnier/anime](https://github.com/juliangarnier/anime) | ~75.4k | 轻量纯 JS 动画引擎：时间轴、交错（stagger）、SVG 路径变形 | **高**（原生 ESM/UMD） | 纯 HTML 页面做入场交错编排、SVG 描边动画的首选轻量引擎 |
| [motiondivision/motion](https://github.com/motiondivision/motion) | ~34k | 原 Framer Motion，声明式弹簧物理与共享布局过渡（`layoutId`） | **中**（主打 React，另有原生 `motion` 轻量包） | React 工程首选；原生页可借鉴其弹簧参数与布局过渡思路 |
| [greensock/GSAP](https://github.com/greensock/GSAP) | ~31.6k | 工业级时间轴 + `ScrollTrigger` 滚动叙事 + `Flip` 插件 | **高**（原生 JS） | 复杂多段叙事页、滚动联动动画、HyperFrames 视频渲染标配 |
| [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) | ~17.3k | 现代高级展示页标配的丝滑惯性平滑滚动引擎 | **高**（纯 JS） | 仅用于 B 档展示/叙事页提升滚动阻尼感；A 档聊天工作台慎用 |
| [formkit/auto-animate](https://github.com/formkit/auto-animate) | ~14k | **一行代码**让任意父容器的子元素增删/重排自动获得平滑动画 | **极高**（纯 JS 零配置） | **圆桌厅堂强烈推荐**：新消息气泡弹入、成员拖拽换顺位、折叠面板平滑重排 |

---

## 流派三：2D Canvas 粒子与矢量状态机

**底层管线**：HTML5 `<canvas>` 2D 内存位图每帧重绘 / SVG 矢量时间轴播放。

| 仓库 | 近似 ★ | 核心卖点 | 零构建友好度 | 推荐用法 |
| :--- | :--- | :--- | :--- | :--- |
| [airbnb/lottie-web](https://github.com/airbnb/lottie-web) | ~31.7k | 原生渲染 AE 导出的轻量化 JSON 矢量动画 | **高**（纯 JS + JSON） | 精致小图标、空状态插画、吉祥物待机小动效 |
| [tsparticles/tsparticles](https://github.com/tsparticles/tsparticles) | ~9k | 高度可定制的粒子背景引擎（星空、星座连线、浮尘、烟花） | **高**（纯 JS/ESM） | 可开关的轻量星空/浮尘氛围背景，务必限制粒子数并配后台休眠 |

---

## 流派四：WebGL / GLSL Shader 沉浸氛围与 3D 场景

**底层管线**：WebGL（及演进中的 WebGPU）调用显卡成千上万核心并行执行 Fragment/Vertex Shader。

| 仓库 | 近似 ★ | 核心卖点 | 零构建友好度 | 推荐用法 |
| :--- | :--- | :--- | :--- | :--- |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | ~120k | Web 3D 渲染基石，场景/灯光/材质/着色器全栈能力 | **高**（ESM importmap 可用） | 沉浸式 3D 展厅、空间交互背景 |
| [PavelDoGreat/WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) | ~17k | 现象级鼠标交互实时流体模拟着色器 | **中**（可独立嵌入 Canvas） | 视觉冲击力拉满的实验性封面/展厅；切忌常驻工作台耗电 |
| [tengbao/vanta](https://github.com/tengbao/vanta) | ~7.5k | 几行 JS 给任意 `<div>` 挂上 3D 雾气、星网、波浪、飞鸟背景 | **高**（原生 JS） | 最省事的 WebGL 氛围层，适合做“可开关”的主题背景 |
| [brunosimon/folio-2019](https://github.com/brunosimon/folio-2019) | ~4.7k | 整页级 3D 交互标杆（开小车游览个人主页） | 学习参考 | 观摩 3D 物理交互与网页叙事结合的天花板案例 |

---

## 流派五：现代 Design Engineering 复制即用生态（高审美灵感源）

**底层管线**：React + Tailwind + CSS/Motion/GLSL 组合。

| 仓库 | 近似 ★ | 核心卖点 | 零构建友好度 | 推荐用法 |
| :--- | :--- | :--- | :--- | :--- |
| [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) | ~50.5k+ | 极光、丝绸、星云、磁吸卡片、逐字浮现等现代视觉词汇大全 | **低**（React 原生） | **原生页扒原理宝库**：看中哪个效果，只扒它的 CSS/GLSL 核心逻辑 |
| [magicuidesign/magicui](https://github.com/magicuidesign/magicui) | ~23.7k+ | **Border Beam（流光边框）**、**Animated Beam（节点光束连线）**、流星、Bento Grid | **低**（React + Tailwind） | **AI 多 Agent 界面绝配**：扒出流光边框与 SVG 光束连线，原生复刻到圆桌厅堂 |
