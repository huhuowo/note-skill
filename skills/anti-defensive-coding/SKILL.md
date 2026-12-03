---
name: anti-defensive-coding
description: >-
  Use this skill when writing, refactoring, debugging, or reviewing code (Python, JS/TS,
  C++, Go, etc.) to eliminate AI's over-defensive programming habits—such as silent try-catch
  swallowing, excessive null/fallback coalescing that hides contract bugs, fake-passing tests,
  or redundant boilerplate checks inside trusted internal boundaries.
---

> 公开发布脱敏版 · 版本日期：`2026-12-03`（每周日定期同步更新；已去除本地私有路径与内部协作信息）

# 消除过度防御性编程（Anti-Defensive Coding）

> **立册日期**：2026-12-02（PST｜用户拍板创建，供全员 Coding Agent 与本机/外接强代码模型通用）
> **核心目标**：专治 AI 写代码时为了“看起来不报错”而疯狂加兜底、吞异常、造「波将金村」式假绿灯的顽疾。**好代码不是永不报错，而是把不该发生的错误尽早、响亮、带根因地炸出来（Fail Fast）**。

---

## 一、识别五种典型的「AI 过度防御」毒瘤

在写代码或 Code Review 时，遇到以下五种味道立刻亮红灯：

1. **静默吞错（Silent Catch / Swallow）**
   - ❌ 症状：`try { ... } catch (e) { return null; }` 或 `except Exception: pass` 或只打一行模糊日志就假装成功继续往下跑。
   - 💥 后果：真正坏掉的数据静默流入下游，把原本 1 秒能定位的报错拖成半小时查不出的幽灵 Bug 或静默数据损坏。
2. **契约内过度判空与假默认值（Excessive Fallback Coalescing）**
   - ❌ 症状：函数内部对明明由上游契约保证必存在的字段写满 `data?.user?.profile?.name || "unknown"`、`res.get("id", 0)`。
   - 💥 后果：字段名拼错、API 协议悄悄变了、上游传了脏对象，程序居然全用 `"unknown"` / `0` 糊弄过去了，问题彻底被掩盖。
3. **跨层重复校验（Paranoid Internal Guards）**
   - ❌ 症状：在每个内部私有函数开头都把参数重新 `if (!x) return;` 校验一遍，把 20 行清晰逻辑淹没在 60 行防御样板代码里。
4. **为了跑通测试而写「波将金村」兜底（Reward-Hacking Fallback）**
   - ❌ 症状：测试或运行报错时，不查真正根因，而是加一个 `if (result === undefined) return expectedDefault;` 或调宽断言阈值硬凑通过。
5. **用宽泛异常掩盖特定错误（Catch-All Masking）**
   - ❌ 症状：只想处理“文件不存在”，却抓了整个 `Exception`，把语法错、权限错、内存错、编码错统统吞成“文件不存在”。

---

## 二、铁打的纠偏准则（怎么写才对）

### 1. 边界收口，内部信任（Validate at Boundaries, Trust the Core）
- **只在系统外部边界做严格校验**：用户输入、HTTP 请求体、第三方 API 响应、磁盘/环境变量读取、CLI 参数。
- **一过边界立刻转成强类型/确定结构**；进入内部核心逻辑后，**信任内部契约**，不写多余的层层判空和假默认值。

### 2. 尽早失败，响亮报错（Fail Fast, Fail Loud）
- 遇到违反内部不变式（Invariant）或缺失必需配置/字段的情况，**直接抛出带清晰上下文的异常或断言失败**（说明“期望什么、实际收到什么、在哪一步”），绝不塞一个假默认值蒙混过关。

### 3. 只捕获「你能真正恢复」的特定异常
- 写 `try / catch` 前必须回答一个问题：**“抓住这个错之后，我能做有意义的恢复（重试、切备用路径、释放资源、给用户明确错误提示）吗？”**
- 如果不能——**别抓！让它往上抛给顶层统一错误处理。**
- 如果必须抓——**只抓精确异常类型**（如 `FileNotFoundError`、`ENOENT`、`TimeoutError`），绝不无脑 `catch (e)` / `except Exception` 一锅端。

### 4. 禁止无依据的静默降级
- 除非需求明确要求“某非核心功能失败时可降级（并显式提示用户/写告警）”，否则**严禁擅自把硬失败降级成静默空结果**。

---

## 三、写完代码后的 10 秒自检清单

提交或交付任何代码前，快速扫四眼：
- [ ] 有没有空的 `catch` / `except: pass` 或吃掉报错返回 `null`/`[]`/`false` 的地方？
- [ ] 有没有对“本该必存在”的内部字段滥用 `?.`、`?? ""`、`.get(k, default)`？
- [ ] `try` 块是不是包得太大，把不该吞的逻辑错误也罩进去了？
- [ ] 如果我故意把上游一个关键字段名改错，这段代码是**立刻清晰报错**，还是**默默吐出假数据假装成功**？

---

## 四、关联原则
- 对应 Obsidian 笔记：`Information/Information-Tech.md` `#25. 防御性编程（Defensive Programming）与 AI「过度吞错」陷阱`、`#41. 鲁棒性（Robustness / 稳健性）`
- 与 `ai-code-animation` 中的「反防御性创作」互为镜像：前者消除**代码里的过度保底与假绿灯**，后者消除**创作里的过度安全与平庸罐头**。
