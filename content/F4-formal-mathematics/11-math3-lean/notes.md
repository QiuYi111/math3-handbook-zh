---
title: 补充阅读
---

## 历史

本章介绍的工具都很新。Lake 是 Lean 4 的构建系统和包管理器，随 Lean 4 一同发布。版本管理器`elan`按其自述是`rustup`的分支，后者为 Rust 做同样的事 [@elan2026]。Rust 与 Lean 都有这样一对文件：一个固定编译器版本，一个锁文件固定每个包的版本。Lean 在 2024 年为属性`deprecated`增加了日期，Mathlib 现在要求每处弃用都注明日期，并在六个月后删除旧的别名 [@mathlibstyle2026]。Lean 的月度发布和 Mathlib 的同名标签，使一个项目的固定版本只需在每个文件中写一行 [@leanreleases2026]。

文本与 Lean 声明之间的关联早于 math3-lean。在`leanblueprint`中，命令`\lean`为蓝图中的一个节点指明证明它的 Lean 声明，工具会在这些声明被证明后给该节点上色 [@massot2021]。第 10 章用过这样的蓝图。math3-lean 则反过来：标签写在 Lean 里，由属性检查它，文本只引用这个标签 [@math3lean2026]。

## 今后的发展

本系列中每获得一个代码库的卷都按第 11.5 节的方式建立关联，因此@fig:m3l-coverage中的计数会随 math3-lean 的每次发布而增加。Mathlib 本身也在每个拉取请求上做同类检查，规模大得多 [@mathlib2026]。

## 其他书籍

math3-lean 的 README 简要说明了文件结构、构建方法、练习和检查，其 CONTRIBUTING 文件规定了新增章节和新卷的规则 [@math3lean2026]。math3-lean 遵循 Mathlib 风格指南中的命名、弃用和拉取请求规则 [@mathlibstyle2026]。
