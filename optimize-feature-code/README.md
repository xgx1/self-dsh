# 代码极简化优化（optimize-feature-code）

> 一条三阶段链路把代码里的过度工程榨干：先极简化、再收集技术债务、最后专门复审一遍过度工程。

## 什么时候用

用户说出这些词时触发：

- 「优化代码」
- 「极简化」
- 「ponytail 优化」

## 怎么用

本技能**没有 shell 命令**，它是一段技能编排：按顺序执行下面三个阶段（三个都在 `ponytail` 这一个技能里，2026-12-16 起单入口）。

### Step 1：极简化 —— 加载 `ponytail`

全仓或针对性极简化：

- 删除无用代码、过度抽象
- 用标准库替代自定义实现
- 遵循 YAGNI 原则

### Step 2：收集技术债务 —— 读 `ponytail` 的 `references/debt.md`

收集代码里所有 `shortcut:`（旧代码可能是 `ponytail:`）注释，生成技术债务清单。

### Step 3：过度工程复审 —— 读 `ponytail` 的 `references/review.md`

对优化后的代码做专门审查，找出遗漏的过度工程。

## 出口标准

代码最简；技术债务已记录且可见。

## 前置条件

- 只需 `ponytail` 一个技能可用（`references/debt.md` 与 `references/review.md` 在它目录里）；旧的独立条目 `ponytail-debt` / `ponytail-review` 已于 2026-12-16 合并停用。

## 注意事项 / 已知坑

- SKILL.md 只有阶段编排与各阶段职责，**每一步的具体做法以被引用文件为准**（详细步骤见 `ponytail` 的 `references/`）。
- 三个阶段是有序的：先动手简化、再记录遗留、最后复审，不要跳过 Step 2 直接出结论——否则 `ponytail:` 留下的刻意简化会失去追踪。
