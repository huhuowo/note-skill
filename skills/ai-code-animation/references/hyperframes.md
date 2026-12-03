> 公开发布脱敏版 · 版本日期：`2026-12-03`（每周日定期同步更新；已去除本地私有路径与内部协作信息）

# 选读分册 01 · HyperFrames（HTML / CSS / JS + GSAP 确定性视频引擎）

> **来源仓库**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)（2026-12-02 公开检索参考：约 73k–93k+ Stars｜验证状态：基于公开文档与仓库检索提炼，本机尚未实装跑通渲染）
> **触发条件**：仅当选择「纯前端高自由度 + 确定性 MP4 成片」（Harness 第 2 档）、需要 HTML/CSS/GSAP 写动态图形、视觉大片或快速单次作品时按需读取。

---

## 一、核心渲染契约（Render Contract）

HyperFrames 的本质是**确定性时间轴无头捕获引擎**——不依赖浏览器实时 `requestAnimationFrame`（避免掉帧与机器性能差异），而是按帧主动 seek 暂停态时间轴，逐帧截屏并经 FFmpeg 封装为 MP4/WebM。

### 1. DOM 结构与时间属性
- 入口文件为 `index.html`（根合成），子场景拆放在 `compositions/` 目录。
- 所有时间与轨道关系通过标准 `data-*` 属性直接声明在 HTML 节点上：

```html
<div id="root" data-composition-id="intro" data-start="0" data-duration="3" data-width="1920" data-height="1080">
  <h1 id="title" class="clip" data-start="0" data-duration="3" data-track-index="0">HyperFrames</h1>
</div>
```

### 2. GSAP 暂停态时间轴注册（硬规则）
- **严禁使用自动播放的自由动画**；所有 GSAP 动效必须创建为 `paused: true` 的时间轴，并挂载到 `window.__timelines[<compositionId>]` 供引擎逐帧 seek：

```javascript
const timeline = gsap.timeline({ paused: true });
timeline.fromTo(
  "#title",
  { opacity: 0, y: 32 },
  { opacity: 1, y: 0, duration: 0.6, ease: "power3.out" },
  0
);
window.__timelines = window.__timelines || {};
window.__timelines.intro = timeline;
```

- **性能与平滑度红线**：动效属性优先只改 GPU 合成层属性（`transform`、`opacity`），避免触发重排的属性（`top`、`left`、`width`、`height`）。

---

## 二、本地素材与音频同步规范

- 所有音视频、BGM、SFX 必须落地在本项目 `assets/` 目录内，渲染阶段**禁止实时发外网请求**。
- 可用 `npx hyperframes audio <file>` 测量音频节拍/时长，或结合 Whisper 字幕对齐，把关键视觉触发点精确锚定到音频时间戳。

---

## 三、标准 CLI 工作流与安装

```bash
# 1. 初始化脚手架（自带 Agent 规范）
npx hyperframes init <dir>

# 2. 浏览器实时预览
npx hyperframes preview

# 3. 静态校验布局、脚本与对比度（硬门禁）
npx hyperframes check
npx hyperframes lint

# 4. 关键帧抽样截图供人工/Agent 验收（防盲渲）
npx hyperframes snapshot --at 0,2,5

# 5. 确定性渲染输出 MP4
npx hyperframes render --output output.mp4

# 可选：导入官方 Skill 或迁移工具
npx skills add https://github.com/heygen-com/hyperframes --skill remotion-to-hyperframes
```

---

## 四、给 6.2 Astra 等强代码模型的约束清单

把任务交给强代码模型落地 HyperFrames 时，在规格书里必须写死四条：
1. 明确画布分辨率（如 `1920x1080` 或竖屏 `1080x1920`）、总时长与每个 `data-composition-id` 的起止秒数；
2. 明确要求所有动效注册进 `window.__timelines` 且 `paused: true`，禁用 `setInterval` / 自由 `requestAnimationFrame` 驱动视觉；
3. 明确缓动曲线（如 `power3.out` / `expo.out` / 自定义贝塞尔），禁止默认线性平推；
4. 要求输出后先跑 `check` / `lint` 与多时间点 `snapshot` 视觉抽检，再执行最终 `render`。
