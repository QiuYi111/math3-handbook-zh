---
title: math3-lean 是如何构建、与书关联并接受检查的
---

本系列的各卷用 Markdown 陈述定义和定理，另有一个独立的 Lean 项目为它们作证明。这个项目就是 math3-lean。第 10 章从外部看大型项目，本章则从内部看一个项目。本章介绍文件的结构，每个 Lean 声明与书中标签的关联，检查这些关联的程序，以及把项目固定在某个 Lean 和 Mathlib 版本上的做法。@fig:m3l-opening展示了这一思路。

::: figure fig:m3l-opening {fig=f4-m3l-opening width=1.0}
手册与 math3-lean 之间的关联。左侧是 A1 线性代数在 Markdown 中的标签，右侧是带有相同标签的 Lean 声明。程序`bookexport`把这些关联收集到`book.json`中，手册中的文件`EDITION`则固定了本书所用的 math3-lean 提交。所有名称都来自该提交。
:::

## 目标

学完本章，你将能够：

- 查找书中某条陈述的Lean声明，包括其文件名、行号和状态；
- 阅读`lakefile.toml`、`volumes.json`以及`book.json`中的一个条目；
- 将声明与标签关联，并说明`checkaxioms`和`checkimports`所拒绝的内容；
- 解释工具链固定版本，并在 Mathlib 重命名某条引理后修复文件。
- 按 math3-lean 的形式编写一道练习的占位证明及其解答。

## 预备知识

需要本书第 1 至第 5 章的内容：`sorry`和`#print axioms`（@def:ide-sorry），标准公理（@def:tac-standard-axioms），以及 Mathlib 的命名空间和导入关系（@def:mlib-import-graph）。第 10 章有帮助，但本章并不用到它。若要在 Lean 中运行练习，你还需要检出 math3-lean 代码，并准备约 5 GB 磁盘空间存放 Mathlib 缓存。
