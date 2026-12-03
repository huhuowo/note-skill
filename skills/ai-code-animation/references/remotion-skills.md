> 公开发布脱敏版 · 版本日期：`2026-12-03`（每周日定期同步更新；已去除本地私有路径与内部协作信息）

# 选读分册 03 · Remotion 官方 Agent Skills（React 工程化视频框架）

> **来源仓库**：[remotion-dev/skills](https://github.com/remotion-dev/skills)（2026-12-02 公开检索参考：约 8.6k Stars；配套官方插件 [remotion-dev/claude-code-plugin](https://github.com/remotion-dev/claude-code-plugin)｜验证状态：基于公开文档与仓库检索提炼，本机尚未实装跑通渲染）
> **触发条件**：仅当需要**系列化栏目模板、高度组件复用、数据驱动批量出片**（Harness 第 3 档，React + TypeScript 技术栈）时按需读取。

---

## 一、核心组件与时间轴规范（`remotion-best-practices` 精华）

Remotion 的核心是把视频的每一帧映射为纯函数 `UI = f(frame)`。写代码时必须守住四条硬约束：

### 1. 严禁 CSS 自由过渡与定时器
- 一切运动状态必须由 `useCurrentFrame()` 和 `useVideoConfig()` 驱动；禁止使用 CSS `transition`、`@keyframes` 或 `setTimeout`（无头并发渲染时会错帧或失效）。

### 2. 物理弹簧（`spring`）
- 除非风格明确要求弹性卡通感，否则应避免过度回弹；官方推荐平滑自然无多余弹跳的基准配置为 **`{ damping: 200 }`**（按需微调 `stiffness` / `mass`）。
- 始终传入从 Hook 获取的 `frame` 与 `fps`，不要把帧率写死成数字。

### 3. 数值插值（`interpolate`）
- `inputRange` 必须严格单调递增，并与场景帧区间对齐。
- **必须显式指定边界夹紧**：加上 `extrapolateLeft: 'clamp'` 和 `extrapolateRight: 'clamp'`，防止元素在关键帧区间之外继续缩放、漂移或爆出画布。

### 4. 场景隔离与相对时间（`<Sequence>` / `<Series>`）
- 每个独立镜头、字幕轨、音效层用 `<Sequence from={...} durationInFrames={...}>` 或 `<Series.Sequence>` 隔离，保持 Remotion Studio 时间轴清晰可调。
- 帧偏移量一律按 `fps * 秒数` 或相对前序镜头时长计算，禁止散落硬编码魔法帧数，确保日后把 30fps 切成 60fps 时全片节奏不乱。

---

## 二、官方 Skill 安装与常用命令

```bash
# 通过 Remotion CLI 或通用 skills CLI 安装官方技能包
npx remotion skills add
# 或
npx skills add remotion-dev/skills

# 本地实时预览 Studio
npm run dev

# 命令行无头渲染 MP4
npx remotion render <CompositionId> out/video.mp4
```

---

## 三、何时选 Remotion vs. HyperFrames
- 做**固定 B 站专栏/系列科普、需要沉淀可复用 React 组件库、或者批量读取 JSON/CSV 生成数据视频** → 选 **Remotion**；
- 做**一次性高创意视觉大片、实验艺术动效、零 React 样板束缚的快速冲刺** → 选 **HyperFrames**（见 [hyperframes.md](hyperframes.md)）。
